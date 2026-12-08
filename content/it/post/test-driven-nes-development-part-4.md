---
layout: post
title: "Sviluppo NES test-driven (4): muovere lo sprite"
description: "Far comparire lo sprite, guidarne il movimento con gli input del controller tramite TDD, rifattorizzare in un modulo player pulito e tirare le somme della serie"
categories: [programmazione, testing]
tags: [nes, retrogaming, c, lua, testing, tdd, llvm-mos, nesdoug, mesen, podman]
series: ["Test-driven NES development"]
series_order: 4
translationKey: test-driven-nes-development-part-4
author: Andrea Manzini
date: 2026-12-08
---

## 🔁 Dove eravamo rimasti

Nella [parte 3](/it/post/test-driven-nes-development-part-3/) abbiamo generalizzato la routine del saluto, estratto l'helper `T.check_text` nell'harness Lua e scritto `tests/sprite.lua`, che cerca lo sprite del giocatore nella memoria OAM (Object Attribute Memory). La suite si era chiusa in rosso perché nessun codice scriveva ancora nella OAM.

Oggi chiudiamo il cerchio:

1. 🟢 far passare `sprite.lua` scrivendo lo sprite nella OAM
2. 🔴 scrivere `tests/movement.lua` aspettandoci che il d-pad muova lo sprite
3. 🟢 leggere il controller e aggiornare le coordinate del giocatore
4. 🔵 rifattorizzare lo stato e il rendering in un modulo C, dare una palette distinta allo sprite ed estrarre un helper OAM in Lua
5. 🏁 fare un bilancio di cosa offre il TDD su questo hardware e di dove i test su emulatore mostrano i loro limiti

Il codice si trova sul branch [`part-4`](https://github.com/ilmanzo/nes-tdd-demo/tree/part-4) di [nes-tdd-demo](https://github.com/ilmanzo/nes-tdd-demo): `git clone -b part-4 https://github.com/ilmanzo/nes-tdd-demo`.

<!--more-->

## 🟢 GREEN: compare lo sprite

Il test si aspetta il tile 64 (`@` in `Alpha.chr`) alle coordinate X=120, Y=112 nella OAM.

In `neslib`, la CPU scrive i dati degli sprite in un buffer RAM da 256 byte (`OAM_BUF`). Durante il vertical blanking (NMI), il canale DMA hardware copia quel buffer nella memoria OAM della PPU in circa 513 cicli di clock.

Per far passare il test con il minimo codice indispensabile, impostiamo la palette degli sprite e registriamo lo sprite a ogni frame:

```c
int main(void) {
    pal_bg(palette);
    pal_spr(palette);
    ppu_off();
    greet(12, 14);
    greet(4, 6);
    ppu_on_all();

    while (1) {
        ppu_wait_nmi();
        oam_clear();
        oam_spr(120, 112, 64, 0);
    }

    return 0;
}
```

`pal_spr(palette)` imposta la tabella delle palette degli sprite all'indirizzo PPU `$3F10`. Nel ciclo principale, `oam_clear()` nasconde fuori schermo gli sprite non utilizzati (coordinata Y 255), mentre `oam_spr(x, y, tile, attr)` posiziona la `@` a (120, 112).

Ricompiliamo nel container:

```
$ make podman
...
Memory region         Used Size  Region Size  %age Used
              zp:          15 B        224 B      6.70%
             ram:         288 B       1536 B     18.75%
         chr_rom:          8 KB         8 KB    100.00%
         prg_rom:         32 KB        32 KB    100.00%
[SUCCESS] Built nes-tdd-demo.nes for NES NROM
```

L'occupazione di RAM passa da 32 a 288 byte: la differenza sono i 256 byte del buffer shadow OAM allocato da `neslib`.

Eseguiamo la suite:

```
$ make test
...
== tests/hello_again.lua
PASS: nametable row 6 col 4 expected "HELLO" got "HELLO"
1 checks, 0 failed
ALL PASSED
== tests/sprite.lua
PASS: sprite expected tile 64 at x=120 y=112, OAM entry 0 is y=112 tile=64 x=120
1 checks, 0 failed
ALL PASSED
```

![lo sprite a schermo](/img/nes_tdd/nes-tdd-4-sprite.png)

## 🔴 RED: muoversi con il d-pad

Il passo successivo è muovere il personaggio con il controller.

Nella [parte 1](/it/post/test-driven-nes-development-part-1/) avevamo configurato il test runner con `--nes.port1.type=NesController`. In `tests/lib.lua`, l'harness inietta gli input durante l'evento `emu.eventType.inputPolled`:

```lua
emu.addEventCallback(function()
  local ok, err = pcall(function() emu.setInput(held, 0) end)
  if not ok then print("ERROR " .. tostring(err)); emu.stop(EXIT_ERROR) end
end, emu.eventType.inputPolled)
```

L'helper `T.press(buttons, n)` imposta `held = buttons` per `n` frame, cede il controllo nei frame loop e poi azzera la tabella.

Scriviamo `tests/movement.lua`:

```lua
local T = dofile((os.getenv("ROOT") or ".") .. "/tests/lib.lua")

local START_X = 120

T.run(function()
  T.wait(10)
  local x_before = emu.read(3, T.OAM)
  T.check(x_before == START_X, string.format("initial sprite x expected %d got %d", START_X, x_before))

  -- Move right 10 frames
  T.press({right = true}, 10)
  T.wait(1)

  local x_right = emu.read(3, T.OAM)
  T.check(x_right == START_X + 10, string.format("FAIL: sprite x expected %d after moving right, got %d (was %d)", START_X + 10, x_right, x_before))

  -- Move left 5 frames (wait for release first)
  T.wait(2)
  T.press({left = true}, 5)
  T.wait(1)

  local x_left = emu.read(3, T.OAM)
  T.check(x_left == START_X + 5, string.format("FAIL: sprite x expected %d after moving left, got %d (was %d)", START_X + 5, x_left, x_right))

  T.shot("movement")
end, 60)
```

Il test inserisce `T.wait(2)` tra il rilascio di Destra e la pressione di Sinistra. I giochi NES leggono i registri dei controller a 60 Hz. Se una direzione viene rilasciata nello stesso identico frame in cui ne viene premuta un'altra senza un frame vuoto, le logiche di rilevamento dei fronti nel game loop possono perdere il cambio di stato. Un rilascio esplicito evita sovrapposizioni tra una verifica e la successiva.

Aggiungiamo `tests/movement.lua` a `TESTS` nel `Makefile` e lanciamo `make test`:

```
$ make test
...
== tests/sprite.lua
PASS: sprite expected tile 64 at x=120 y=112, OAM entry 0 is y=112 tile=64 x=120
1 checks, 0 failed
ALL PASSED
== tests/movement.lua
PASS: initial sprite x expected 120 got 120
FAIL: sprite x expected 130 after moving right, got 120 (was 120)
2 checks, 1 failed
1 FAILED
RED: tests/movement.lua has failing checks
make: *** [Makefile:33: test] Error 1
```

Lo sprite parte da X=120. Dopo 10 frame con Destra premuto si trova ancora a X=120 perché nessun codice legge ancora il controller.

## 🟢 GREEN: leggere il controller

Per soddisfare il test, memorizziamo le coordinate del giocatore in variabili dedicate e leggiamo la porta 0 del controller con `pad_poll(0)` di `nesdoug`:

```c
static unsigned char pad;
static unsigned char player_x = 120;
static unsigned char player_y = 112;

int main(void) {
    pal_bg(palette);
    pal_spr(palette);
    ppu_off();
    greet(12, 14);
    greet(4, 6);
    ppu_on_all();

    while (1) {
        ppu_wait_nmi();
        pad = pad_poll(0);
        if (pad & PAD_RIGHT) {
            player_x++;
        }
        if (pad & PAD_LEFT) {
            player_x--;
        }
        oam_clear();
        oam_spr(player_x, player_y, 64, 0);
    }

    return 0;
}
```

`pad_poll(0)` legge la porta 1 (`$4016`), invia il segnale di strobe allo shift register e restituisce una maschera a 8 bit con lo stato dei pulsanti (`PAD_A`, `PAD_B`, `PAD_SELECT`, `PAD_START`, `PAD_UP`, `PAD_DOWN`, `PAD_LEFT`, `PAD_RIGHT`).

Ricompiliamo ed eseguiamo di nuovo:

```
$ make podman && make test
...
== tests/sprite.lua
PASS: sprite expected tile 64 at x=120 y=112, OAM entry 0 is y=112 tile=64 x=120
1 checks, 0 failed
ALL PASSED
== tests/movement.lua
PASS: initial sprite x expected 120 got 120
PASS: sprite x expected 130 after moving right, got 130 (was 120)
PASS: sprite x expected 125 after moving left, got 125 (was 130)
3 checks, 0 failed
ALL PASSED
```

Dieci frame verso destra hanno portato X da 120 a 130, e cinque frame verso sinistra lo hanno riportato a 125. Lo schermo dell'emulatore mostra lo sprite che si muove avanti e indietro:

{{< video src="/img/nes_tdd/nes-tdd-4-movement.mp4" type="video/mp4" preload="auto" autoplay="true" loop="true" muted="true" >}}

## 🔵 BLUE: rifattorizzazione a suite verde

Con tutti i test verdi, tre aspetti richiedono pulizia:

1. `src/main.c` gestisce palette, scritture nella nametable, lettura del controller, coordinate e disegno dello sprite in un unico file.
2. Al momento lo sprite usa la subpalette 0, condividendo lo stesso colore bianco (`$30`) del testo "HELLO".
3. Sia `tests/sprite.lua` che `tests/movement.lua` calcolano gli offset OAM moltiplicando `i * 4`.

### 1. Estrarre il modulo del giocatore e dare colore allo sprite

Nell'architettura grafica del NES, il byte 2 di ciascun record OAM memorizza gli attributi dello sprite. I bit 0 e 1 scelgono quale delle quattro subpalette sprite a 3 colori applicare.

La tabella delle palette in `main.c` definisce quattro gruppi:
- Subpalette 0: `$0f, $00, $10, $30` (toni di grigio e bianco, usata per il testo di sfondo)
- Subpalette 1: `$0f, $01, $11, $31` (blu)
- Subpalette 2: `$0f, $06, $16, $26` (rossi, fino al rosso corallo acceso `$26`)
- Subpalette 3: `$0f, $09, $19, $29` (verdi)

Impostando l'attributo `2`, lo sprite del giocatore viene disegnato in rosso corallo, distinguendosi subito dal testo bianco sullo sfondo.

Spostiamo stato, attributi e logica in `src/player.h` e `src/player.c`:

```c
// src/player.h
#ifndef PLAYER_H
#define PLAYER_H

void player_init(void);
void player_update(unsigned char pad);
void player_draw(void);

#endif
```

```c
// src/player.c
#include "player.h"
#include <neslib.h>

#define PLAYER_TILE 64
#define PLAYER_ATTR 2 // Subpalette 2: rosso corallo ($26), distinto dal testo bianco

static unsigned char player_x;
static unsigned char player_y;

void player_init(void) {
    player_x = 120;
    player_y = 112;
}

void player_update(unsigned char pad) {
    if (pad & PAD_RIGHT) {
        player_x++;
    }
    if (pad & PAD_LEFT) {
        player_x--;
    }
}

void player_draw(void) {
    oam_spr(player_x, player_y, PLAYER_TILE, PLAYER_ATTR);
}
```

`src/main.c` si riduce all'inizializzazione e a un ciclo di quattro righe:

```c
int main(void) {
    pal_bg(palette);
    pal_spr(palette);
    ppu_off();
    greet(12, 14);
    greet(4, 6);
    player_init();
    ppu_on_all();

    while (1) {
        ppu_wait_nmi();
        pad = pad_poll(0);
        player_update(pad);
        oam_clear();
        player_draw();
    }

    return 0;
}
```

Poiché il `Makefile` compila `SRCS = $(wildcard src/*.c src/*.s)`, `player.c` viene incluso automaticamente senza modificare le regole di build.

### 2. Estrarre `T.oam(i)` in Lua

In `tests/lib.lua` aggiungiamo un helper che restituisce una voce OAM come tabella:

```lua
function T.oam(i)
  local base = (i or 0) * 4
  return {
    y = emu.read(base, T.OAM),
    tile = emu.read(base + 1, T.OAM),
    attr = emu.read(base + 2, T.OAM),
    x = emu.read(base + 3, T.OAM),
  }
end
```

`tests/movement.lua` diventa più compatto:

```lua
local T = dofile((os.getenv("ROOT") or ".") .. "/tests/lib.lua")

local START_X = 120

T.run(function()
  T.wait(10)
  local x_before = T.oam(0).x
  T.check(x_before == START_X, string.format("initial sprite x expected %d got %d", START_X, x_before))

  T.press({right = true}, 10)
  T.wait(1)

  local x_right = T.oam(0).x
  T.check(x_right == START_X + 10, string.format("FAIL: sprite x expected %d after moving right, got %d (was %d)", START_X + 10, x_right, x_before))

  T.wait(2)
  T.press({left = true}, 5)
  T.wait(1)

  local x_left = T.oam(0).x
  T.check(x_left == START_X + 5, string.format("FAIL: sprite x expected %d after moving left, got %d (was %d)", START_X + 5, x_left, x_right))

  T.shot("movement")
end, 60)
```

Ricompilazione ed esecuzione dei test:

```
== tests/hello.lua
PASS: nametable row 14 col 12 expected "HELLO" got "HELLO"
1 checks, 0 failed
ALL PASSED
== tests/font.lua
PASS: pattern tile "H" (72) expected lit pixels, got 14 non-zero bytes
...
4 checks, 0 failed
ALL PASSED
== tests/hello_again.lua
PASS: nametable row 6 col 4 expected "HELLO" got "HELLO"
1 checks, 0 failed
ALL PASSED
== tests/sprite.lua
PASS: sprite expected tile 64 at x=120 y=112, OAM entry 0 is y=112 tile=64 x=120
1 checks, 0 failed
ALL PASSED
== tests/movement.lua
PASS: initial sprite x expected 120 got 120
PASS: sprite x expected 130 after moving right, got 130 (was 120)
PASS: sprite x expected 125 after moving left, got 125 (was 130)
3 checks, 0 failed
ALL PASSED
```

Tutti e cinque i file di test e i dieci controlli passano in meno di due secondi.

Commentando `player_update(pad);` in `main.c`, `movement.lua` fallisce all'istante mentre `sprite.lua`, `hello.lua` e `font.lua` rimangono verdi, confermando che la suite intercetta ancora le regressioni.

## 🏁 Il bilancio della serie

In quattro articoli abbiamo costruito un programma NES da zero fino ad avere un personaggio controllabile a schermo, scrivendo i test prima del codice a ogni passaggio.

| Parte | Test (Rosso) | Codice (Verde) | Refactor (Blu) |
|---|---|---|---|
| 1 | `hello.lua`: nametable contiene "HELLO" | Progetto vuoto avviabile, palette | - |
| 2 | `font.lua`: CHR ha pixel accesi; `hello_again.lua`: seconda posizione | Scrittura hard-coded; import di `Alpha.chr` via assembly | - |
| 3 | `hello_again.lua`: fallisce sulle coordinate fisse | Funzione `greet(col, row)` | Estrazione di `T.check_text` in `lib.lua` |
| 4 | `sprite.lua`: OAM ha lo sprite; `movement.lua`: d-pad sposta X | `oam_spr()`; `pad_poll(0)` + aggiornamento coordinate | Modulo `player.c/h`; helper `T.oam()` |

### Cosa ci ha dato il TDD

Masterizzare una EPROM o copiare file su una cartuccia flash richiede minuti a ogni iterazione. `make test` verifica l'intera suite in due secondi, fornendo un riscontro immediato sull'organizzazione della memoria e sui registri.

Ha anche fatto emergere vincoli hardware effettivi. Nella parte 2, `hello.lua` passava con lo schermo nero, costringendoci a ispezionare la memoria CHR con `font.lua` per capire come la PPU disegna i tile.

Durante il refactoring delle parti 3 e 4, abbiamo riorganizzato gli helper Lua e i file C con la suite verde, potendo contare su un controllo preciso quando qualcosa si rompeva.

### Cosa i test su emulatore non possono fare

L'harness Lua su emulatore non sostituisce l'hardware reale né il playtesting manuale:

- Si possono verificare le scritture nei registri audio ($4000-$4017), ma il valore di un registro non dice se la musica suona bene o se compaiono disturbi durante il multiplexing dei canali.
- Gli hook Lua scattano a ogni frame o all'accesso in memoria. Verificare la precisione a livello di scanline per split PPU a metà frame, come una barra di stato fissa sopra un'area che scorre, risulta poco pratico negli script.
- Un test può dimostrare che tenere premuto Destra per 10 frame sposta lo sprite di 10 pixel, ma non può valutare se la risposta ai comandi risulti reattiva o legnosa. La sensazione di gioco richiede un controller fisico.
- Casi limite visivi come l'overflow degli sprite (più di 8 sprite sulla stessa scanline) o difetti nei colori della palette sono immediati alla vista, ma complicati da tradurre in asserzioni sulla memoria.

### Come proseguire

Il ciclo test-first si applica direttamente ai passi successivi:

- Limiti dello schermo: tenere premuto Destra per 200 frame, verificare che `x <= 248` e aggiungere il vincolo in `player_update`.
- Movimento verticale: gestire Su e Giù con verifiche sulla coordinata Y.
- Collisioni: inserire un tile ostacolo nella nametable, farci camminare sopra il giocatore e verificare che una variabile della salute scenda.

Il codice completo di tutte e quattro le parti si trova nel repository [nes-tdd-demo](https://github.com/ilmanzo/nes-tdd-demo) sui branch da `part-1` a `part-4`. Per un gioco completo basato su questa impostazione e dotato di dieci suite di test Lua, si può consultare [Hack to the Future](https://github.com/ilmanzo/hw26-hack-to-the-future).
