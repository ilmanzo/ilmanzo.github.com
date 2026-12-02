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

Nella [parte 1](/post/test-driven-nes-development-part-1/) abbiamo allestito un progetto NES vuoto e un test, `tests/hello.lua`, che si aspetta "HELLO" nella nametable alla colonna 12, riga 14. La suite era **rossa**, per il motivo giusto. Oggi faremo due giri del ciclo:

1. 🟢 far passare `hello.lua` con il minimo codice possibile
2. 🔴 notare che il verde non basta: lo schermo è ancora vuoto
3. 🟢 aggiungere un font
4. 🔴 scrivere un test che il codice minimale non può superare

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

Verde. Ed ecco l'emulatore che mostra la stessa ROM:

![verde, ma lo schermo è vuoto](/img/nes_tdd/nes-tdd-2-blank.png)

La nametable contiene *numeri* di tile; ciò che si vede dipende da cosa c'è disegnato in quei tile, e la nostra ROM non ha ancora grafica. Il test è verde e lo schermo è nero: la nostra suite ha una falla.

## 🔴 ROSSO: i pixel

Ecco un nuovo test scritto appositamente per intercettare ciò che il test esistente ha mancato. I pixel risiedono nelle *pattern table*, 8 KB di CHR-ROM sulla nostra cartuccia NROM. Ciascun tile 8×8 usa un formato planare a 2 bit per pixel (2BPP): 8 byte per il bitplane 0 seguiti da 8 byte per il bitplane 1, per un totale di 16 byte a tile. Con la nostra convenzione (numero di tile = codice ASCII), il tile per `H` inizia all'indirizzo PPU `72 * 16`. Una lettera disegnata ha dei byte diversi da zero in quella posizione:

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

Rosso, e per il motivo giusto: nessuna grafica presente.

## 🔤 VERDE: un font nella CHR-ROM

Non ho voglia di disegnare i glifi a mano, e per il NES esistono già font pronti sotto forma di file `.chr`. Ho preso `Alpha.chr` dagli esempi dei tutorial di [nesdoug](https://nesdoug.com/) di Doug Fraker, l'autore della libreria `nesdoug` con cui effettuiamo il link. È rilasciato sotto **licenza MIT**: ho copiato il file e il testo della licenza inalterati dentro `assets/`, come richiesto dalla licenza. Si tratta di un'immagine CHR da 8 KB, l'esatta dimensione della ROM grafica della nostra cartuccia, e numero di tile = codice ASCII, come presuppone il nostro test. Nessuna conversione necessaria.

L'unico compito rimasto è portare gli 8192 byte dentro la ROM, nella sezione che lo script del linker di llvm-mos mappa sulla ROM grafica. Un file assembly fa tutto con una sola direttiva, `src/chr.s`:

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

Da notare che `hello.lua` da solo sarebbe rimasto verde con una CHR-ROM vuota: è stato `font.lua` ad accorgersene.

## 🔴 Di nuovo ROSSO

Ora facciamo fallire il test con la scrittura hard-coded: stesso saluto, ma in un altro punto. `tests/hello_again.lua` è una copia di `hello.lua` con `COL, ROW = 4, 6`, e va per ultimo in `TESTS`:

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

Rosso, per il motivo giusto: gli altri test passano ancora, questo trova zeri dove si aspetta lettere. Tre dettagli:

- sì, `hello_again.lua` duplica `hello.lua`, inclusa `printable`. Siamo sul rosso, e fare refactoring sul rosso è sbagliato: la pulizia aspetta la barra verde nella parte 3.
- il ciclo nel `Makefile` si ferma al primo rosso, così fallisce una sola cosa alla volta. Che è comunque l'ordine naturale del TDD.
- per essere sicuro che il primo verde fosse meritato, ho ripristinato `src/main.c` e ricompilato: `hello.lua` fallisce di nuovo con il suo messaggio. Un test che resta verde senza il codice che testa non dimostra niente.

## 📚 Crediti e letture

- [nesdoug](https://github.com/nesdoug/01_Hello): `Alpha.chr`, licenza MIT, Copyright (c) 2018 Doug Fraker
- il wiki di NESdev sulle [pattern table](https://www.nesdev.org/wiki/PPU_pattern_tables) e sul loro formato dei tile

## ⏭️ Prossimo episodio

Nella parte 3 faremo passare `hello_again.lua` nel modo giusto: una funzione che disegna un saluto in qualsiasi posizione, un helper condiviso nella libreria Lua e i test rimessi in ordine sotto la barra verde. Poi un nuovo rosso: aggiungeremo uno *sprite*.
