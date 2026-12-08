---
layout: post
title: "Sviluppo NES test-driven (3): compare lo sprite"
description: "Generalizzare il saluto hard-coded, ripulire l'harness Lua a suite verde e scrivere il test che fallisce per il primo sprite"
categories: [programmazione, testing]
tags: [nes, retrogaming, c, lua, testing, tdd, llvm-mos, mesen, podman]
series: ["Test-driven NES development"]
series_order: 3
translationKey: test-driven-nes-development-part-3
author: Andrea Manzini
date: 2026-12-04
---

## 🔁 Dove eravamo rimasti

Nella [parte 2](/it/post/test-driven-nes-development-part-2/) abbiamo fatto passare `hello.lua` con il minimo codice indispensabile, caricato un font nella CHR-ROM per far passare anche `font.lua`, e scritto `hello_again.lua`, che si aspetta lo stesso saluto alla colonna 4, riga 6. La suite di test si era chiusa in rosso. Oggi completiamo un intero ciclo TDD passando per tutti e tre i passaggi:

1. 🟢 far passare `hello_again.lua` generalizzando la logica del saluto
2. 🔵 ripulire il codice duplicato nei test Lua ora che la suite è verde
3. 🔴 scrivere un test che fallisce per la funzionalità successiva: mostrare uno sprite a schermo

Il codice si trova sul branch [`part-3`](https://github.com/ilmanzo/nes-tdd-demo/tree/part-3) di [nes-tdd-demo](https://github.com/ilmanzo/nes-tdd-demo): `git clone -b part-3 https://github.com/ilmanzo/nes-tdd-demo`. C'è un commit per ogni passaggio, quindi con `git log` si può ripercorrere l'intero articolo.

<!--more-->

## 🟢 VERDE: generalizzare

Il test che fallisce chiede chiaramente un saluto in una seconda posizione. Sostituiamo la scrittura hard-coded in `main` con una funzione di supporto che accetta le coordinate e la chiamiamo due volte:

```c
static void greet(unsigned char col, unsigned char row) {
    vram_adr(NTADR_A(col, row));
    vram_write("HELLO", 5);
}

int main(void) {
    pal_bg(palette);
    ppu_off();
    greet(12, 14);
    greet(4, 6);
    ppu_on_all();
    ...
```

Niente parametri per il testo, nessuna tabella di saluti e nessun ciclo: nessun test li richiede ancora. Il secondo test ha forzato solo l'astrazione necessaria.

```
$ make podman && make test
...
== tests/hello_again.lua
PASS: nametable row 6 col 4 expected "HELLO" got "HELLO"
1 checks, 0 failed
ALL PASSED
```

Tutta la suite è verde. Il report del linker mostra `ram: 32 B` usati su 1536.

![entrambi i saluti a schermo](/img/nes_tdd/nes-tdd-3-green.png)

## 🔵 BLU: refactoring con rete di protezione

La parte 2 aveva lasciato del codice duplicato di proposito: `hello.lua` e `hello_again.lua` condividevano 16 righe, compreso l'helper `printable()`, e differivano solo per le coordinate. Non li ho toccati mentre la suite era rossa, perché con un test che fallisce un errore di refactoring è indistinguibile da un vero problema nel codice. Ora che siamo verdi, ripulire è sicuro.

La parte condivisa si sposta nell'harness, in `tests/lib.lua`:

```lua
local function printable(s)
  return (s:gsub("[^ -~]", function(c)
    return string.format("\\x%02x", c:byte())
  end))
end

function T.check_text(col, row, expected)
  local got = T.nt_text(col, row, #expected)
  T.check(got == expected, string.format('FAIL: nametable row %d col %d expected "%s" got "%s"', row, col, expected, printable(got)))
end
```

E ciascun file di test si riduce alle proprie asserzioni specifiche:

```lua
local T = dofile((os.getenv("ROOT") or ".") .. "/tests/lib.lua")

T.run(function()
  T.wait(10)
  T.check_text(4, 6, "HELLO")
  T.shot("hello_again")
end, 60)
```

Ogni file di test perde 9 righe nette, mentre l'harness ne guadagna 11. Il conteggio complessivo delle righe cambia appena, ma il prossimo controllo su testo costerà una sola riga e il messaggio di fallimento è definito in un unico posto. L'output di `make test` coincide carattere per carattere con quello precedente, a conferma che il comportamento non è cambiato.

Per verificare che il refactoring non abbia reso i test meno efficaci, possiamo rompere il codice intenzionalmente, proprio come nella parte 2. Rimuovere la chiamata `greet(4, 6)` fa fallire di nuovo la suite con il messaggio originale:

```
== tests/hello_again.lua
FAIL: nametable row 6 col 4 expected "HELLO" got "\x00\x00\x00\x00\x00"
1 checks, 1 failed
1 FAILED
RED: tests/hello_again.lua has failing checks
```

Ripristinando la chiamata la suite torna verde. È così che gli helper dei test crescono in questa serie: `T.check_text` è stato introdotto solo quando è servito a un secondo test.

## 🔴 ROSSO: uno sprite

Gli sprite offrono un altro modo per mostrare grafica a schermo. Invece di scrivere tile in una griglia di sfondo, la PPU disegna fino a 64 oggetti indipendenti descritti nella memoria OAM (Object Attribute Memory), con 4 byte per sprite:

| byte | significato |
|---|---|
| 0 | coordinata Y |
| 1 | numero del tile |
| 2 | attributi (palette, flip, priorità) |
| 3 | coordinata X |

Mesen2 espone questa memoria a Lua come `emu.memType.nesSpriteRam`, mappata nel nostro harness come `T.OAM`. Il nuovo test scandisce queste 64 voci cercando lo sprite nella posizione iniziale del giocatore, vicino al centro dello schermo:

```lua
local T = dofile((os.getenv("ROOT") or ".") .. "/tests/lib.lua")

local PLAYER_TILE, PLAYER_X, PLAYER_Y = 64, 120, 112 -- tile 64 is "@" in the font

-- OAM: 64 sprites x 4 bytes: y, tile, attributes, x
T.run(function()
  T.wait(10)
  local found = false
  for i = 0, 63 do
    local y, tile, x = emu.read(i * 4, T.OAM), emu.read(i * 4 + 1, T.OAM), emu.read(i * 4 + 3, T.OAM)
    if tile == PLAYER_TILE and x == PLAYER_X and y == PLAYER_Y then found = true end
  end
  T.check(found, string.format("FAIL: sprite expected tile %d at x=%d y=%d, OAM entry 0 is y=%d tile=%d x=%d",
    PLAYER_TILE, PLAYER_X, PLAYER_Y, emu.read(0, T.OAM), emu.read(1, T.OAM), emu.read(3, T.OAM)))
  T.shot("sprite")
end, 60)
```

Qualche dettaglio su questo test:

- Il tile 64 corrisponde alla `@` nel nostro font. Il font non ha un blocco pieno per il giocatore, e disegnarne uno distoglierebbe dall'obiettivo. Uno sprite è solo un indice di tile, quindi usare una `@` come nei vecchi roguelike mantiene le cose semplici.
- Il test legge i byte grezzi della OAM per confrontarli con quanto scritto dal codice. La PPU in realtà disegna gli sprite una scanline sotto la coordinata Y memorizzata, ma possiamo ignorare questo scostamento hardware finché codice e test adottano la stessa convenzione.
- Il ciclo di ricerca è scritto inline perché per il momento un solo test ispeziona la OAM. Quando un secondo test richiederà controlli sugli sprite, potremo estrarre un helper `T.oam()` esattamente come abbiamo fatto per `check_text`.
- Il messaggio di fallimento stampa la voce 0 della OAM per permettere di ispezionare ciò che si trova al momento in memoria. All'avvio la OAM viene azzerata, quindi il tile 0 non coincide con il tile 64, evitando falsi positivi.

Aggiungiamo `tests/sprite.lua` a `TESTS`:

```
$ make test
...
== tests/hello_again.lua
PASS: nametable row 6 col 4 expected "HELLO" got "HELLO"
1 checks, 0 failed
ALL PASSED
== tests/sprite.lua
FAIL: sprite expected tile 64 at x=120 y=112, OAM entry 0 is y=0 tile=0 x=0
1 checks, 1 failed
1 FAILED
RED: tests/sprite.lua has failing checks
make: *** [Makefile:33: test] Error 1
```

Il test fallisce come previsto. L'output a schermo non è cambiato perché nulla scrive ancora nella OAM. Per verificare che il test potesse effettivamente passare, ho aggiunto temporaneamente `oam_clear(); oam_spr(120, 112, 64, 0);` nel `main`, ho visto il test diventare verde e ho annullato la modifica.

Questo test verifica che i dati dello sprite siano presenti nella OAM, senza controllare se i pixel compaiano effettivamente a schermo. Proprio come per la configurazione del font nella parte 2, accertarsi dell'output visivo richiederà di ispezionare i pixel renderizzati, cosa di cui ci occuperemo più avanti.

## ⏭️ Prossimi passi

Nella [parte 4](/it/post/test-driven-nes-development-part-4/) faremo passare `sprite.lua` con il minimo codice indispensabile, per poi scrivere il prossimo test che fallisce: tenere premuto un tasto del d-pad per muovere lo sprite. È qui che la configurazione della porta controller della parte 1 tornerà finalmente utile.
