---
layout: post
title: "Sviluppo NES test-driven (2): verde, poi di nuovo rosso"
description: "Far passare il primo test NES con il codice più stupido possibile, inserire un font pronto nella CHR-ROM e scrivere il prossimo test che fallisce"
categories: [programmazione, testing]
tags: [nes, retrogaming, c, lua, testing, tdd, llvm-mos, mesen, podman]
series: ["Test-driven NES development"]
series_order: 2
translationKey: test-driven-nes-development-part-2
author: Andrea Manzini
date: 2026-12-02
cover:
  image: "/img/nes_tdd/nes-console-set.jpg"
  alt: "Console Nintendo Entertainment System con controller"
  caption: "Nintendo Entertainment System. Foto: Evan-Amos, pubblico dominio"
---

## 🔁 Dove eravamo rimasti

Nella [parte 1](/post/test-driven-nes-development-part-1/) abbiamo allestito un progetto NES vuoto e un test, `tests/hello.lua`, che si aspetta "HELLO" nella nametable alla colonna 12, riga 14. La suite falliva come previsto, dato che la nametable non veniva ancora scritta. Oggi faremo due giri del ciclo:

1. 🟢 far passare `hello.lua` con il minimo codice indispensabile
2. 🔴 verificare perché il test passa ma lo schermo resta nero
3. 🟢 caricare un font nella CHR-ROM
4. 🔴 scrivere un test che smaschera la scorciatoia hard-coded

Il codice si trova sul branch [`part-2`](https://github.com/ilmanzo/nes-tdd-demo/tree/part-2) di [nes-tdd-demo](https://github.com/ilmanzo/nes-tdd-demo): `git clone -b part-2 https://github.com/ilmanzo/nes-tdd-demo`.

<!--more-->

## 🟢 VERDE: la cosa più stupida che funziona

Il test legge la nametable, quindi al codice basta piazzare lì cinque byte. La PPU può essere scritta in sicurezza soltanto mentre lo schermo è spento (o durante il vblank), da cui `ppu_off()` / `ppu_on_all()` attorno alla scrittura:

```c
int main(void) {
    pal_bg(palette);
    ppu_off();
    vram_adr(NTADR_A(12, 14));
    vram_write("HELLO", 5);
    ppu_on_all();

    while (1) {
        ppu_wait_nmi();
    }

    return 0;
}
```

Posizione e testo sono hard-coded, di proposito: è la modifica più piccola che soddisfa il test.

```
$ make podman && make test
...
== tests/hello.lua
PASS: nametable row 14 col 12 expected "HELLO" got "HELLO"
1 checks, 0 failed
ALL PASSED
```

Il test passa, ma avviando la ROM nell'emulatore lo schermo rimane completamente nero:

![verde, ma lo schermo è vuoto](/img/nes_tdd/nes-tdd-2-blank.png)

La nametable memorizza soltanto indici di tile. Ciò che appare a video dipende dalla grafica associata a quegli indici, e al momento la nostra cartuccia ha una ROM grafica vuota. Il test passa, ma a schermo non si vede nulla.

## 🔴 ROSSO: i pixel

Per intercettare questo buco serve un test che controlli le pattern table, gli 8 KB di CHR-ROM che contengono la grafica vera e propria dei tile. Ciascun tile 8×8 usa un formato planare a 2 bit per pixel (2BPP): 8 byte per il bitplane 0 seguiti da 8 byte per il bitplane 1, per un totale di 16 byte a tile. Se facciamo corrispondere il numero del tile al codice ASCII, il glifo della `H` inizia all'indirizzo PPU `72 * 16`. Una lettera disegnata deve contenere byte diversi da zero in quell'intervallo:

```lua
T.run(function()
  T.wait(2)
  for ch in ("HELO"):gmatch(".") do
    local lit = 0
    for i = 0, 15 do
      if emu.read(ch:byte() * 16 + i, T.PPU) ~= 0 then lit = lit + 1 end
    end
    T.check(lit > 0, string.format('FAIL: pattern tile "%s" (%d) expected lit pixels, got %d non-zero bytes', ch, ch:byte(), lit))
  end
end, 30)
```

```
$ make test
...
== tests/font.lua
FAIL: pattern tile "H" (72) expected lit pixels, got 0 non-zero bytes
FAIL: pattern tile "E" (69) expected lit pixels, got 0 non-zero bytes
FAIL: pattern tile "L" (76) expected lit pixels, got 0 non-zero bytes
FAIL: pattern tile "O" (79) expected lit pixels, got 0 non-zero bytes
4 checks, 4 failed
4 FAILED
RED: tests/font.lua has failing checks
```

Il test fallisce su tutti e quattro i caratteri perché la CHR-ROM non contiene ancora dati grafici.

## 🔤 VERDE: un font nella CHR-ROM

Non ho voglia di disegnare i glifi a mano, e per il NES esistono già font pronti sotto forma di file `.chr`. Ho preso `Alpha.chr` dagli esempi dei tutorial di [nesdoug](https://nesdoug.com/) di Doug Fraker, autore della libreria con cui effettuiamo il link. È distribuito con licenza MIT: ho copiato il file e la licenza dentro `assets/`. È un'immagine CHR da 8 KB che mappa già i tile sui codici ASCII e riempie esattamente la ROM grafica della cartuccia, senza bisogno di conversioni.

Per inserire questi 8.192 byte nella sezione che lo script del linker di llvm-mos riserva alla ROM grafica, basta un file assembly con una sola direttiva (`src/chr.s`):

```asm
.section .chr_rom,"a",@progbits
.incbin "assets/Alpha.chr"
```

Il `Makefile` compila già ogni file `src/*.c`; ora accetta anche `src/*.s`:

```makefile
SRCS = $(wildcard src/*.c src/*.s)
```

Il report del linker passa da `chr_rom: 0 GB` a:

```
         chr_rom:          8 KB         8 KB    100.00%
```

```
== tests/font.lua
PASS: pattern tile "H" (72) expected lit pixels, got 14 non-zero bytes
...
4 checks, 0 failed
ALL PASSED
```

![HELLO, disegnato con il font](/img/nes_tdd/nes-tdd-2-green.png)

Senza `font.lua`, `hello.lua` sarebbe rimasto verde anche con la CHR-ROM completamente vuota.

## 🔴 Di nuovo ROSSO

Per costringere il codice ad abbandonare le coordinate fisse, aggiungiamo un test che si aspetta lo stesso messaggio in un'altra posizione dello schermo. `tests/hello_again.lua` è una copia di `hello.lua` con `COL, ROW = 4, 6`, e va per ultimo in `TESTS`:

```
$ make test
== tests/hello.lua
PASS: nametable row 14 col 12 expected "HELLO" got "HELLO"
...
== tests/font.lua
PASS: pattern tile "H" (72) expected lit pixels, got 14 non-zero bytes
...
== tests/hello_again.lua
FAIL: nametable row 6 col 4 expected "HELLO" got "\x00\x00\x00\x00\x00"
1 checks, 1 failed
1 FAILED
RED: tests/hello_again.lua has failing checks
make: *** [Makefile:38: test] Error 1
```

![HELLO solo nella vecchia posizione](/img/nes_tdd/nes-tdd-2-red.png)

I test precedenti passano ancora, mentre `hello_again.lua` fallisce trovando byte nulli alla riga 6, colonna 4. Tre note sull'impostazione:

- `hello_again.lua` per ora duplica deliberatamente `hello.lua` e l'helper `printable`. Fare refactoring quando i test sono rossi rischia di mascherare problemi; la pulizia del codice duplicato aspetterà una suite verde nella parte 3.
- il ciclo nel `Makefile` si ferma al primo errore, isolando un problema alla volta.
- ripristinando temporaneamente `src/main.c` si verifica che `hello.lua` torni a fallire. Un test che resta verde anche senza il codice che dovrebbe verificare non serve a nulla.

## 📚 Crediti e letture

- [nesdoug](https://github.com/nesdoug/01_Hello): `Alpha.chr`, licenza MIT, Copyright (c) 2018 Doug Fraker
- il wiki di NESdev sulle [pattern table](https://www.nesdev.org/wiki/PPU_pattern_tables) e sul loro formato dei tile

## ⏭️ Prossimo episodio

Nella [parte 3](https://ilmanzo.github.io/post/it/test-driven-nes-development-part-3/ generalizzeremo la funzione per stampare il testo a coordinate arbitrarie, estrarremo gli helper Lua condivisi ed elimineremo le duplicazioni nei test una volta tornati sul verde. Poi passeremo agli sprite.
