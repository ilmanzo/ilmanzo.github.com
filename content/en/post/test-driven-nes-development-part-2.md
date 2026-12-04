---
layout: post
title: "Test-driven NES development (2): green, then red again"
description: "Making the first NES test pass with the dumbest possible code, putting a ready-made font into CHR-ROM, and writing the next failing test"
categories: [programming, testing]
tags: [nes, retrogaming, c, lua, testing, tdd, llvm-mos, mesen, podman]
series: ["Test-driven NES development"]
series_order: 2
author: Andrea Manzini
date: 2026-12-02
cover:
  image: "/img/nes_tdd/nes-console-set.jpg"
  alt: "Nintendo Entertainment System console with controller"
  caption: "Nintendo Entertainment System. Photo: Evan-Amos, public domain"
---

## 🔁 Where we left

In [part 1](/post/test-driven-nes-development-part-1/) we built a blank NES project and one test, `tests/hello.lua`, that expects "HELLO" in the nametable at column 12, row 14. The suite failed as expected, because nothing was writing to the nametable yet. Today we go around the loop twice:

1. 🟢 get `hello.lua` passing with minimal code
2. 🔴 verify why a passing test still leaves a black screen
3. 🟢 load a font into CHR-ROM
4. 🔴 write a second test that exposes the hard-coded shortcut

The code is on branch [`part-2`](https://github.com/ilmanzo/nes-tdd-demo/tree/part-2) of [nes-tdd-demo](https://github.com/ilmanzo/nes-tdd-demo): `git clone -b part-2 https://github.com/ilmanzo/nes-tdd-demo`.

<!--more-->

## 🟢 GREEN: the dumbest thing that works

The test reads the nametable, so the code only has to put five bytes there. The PPU can be written safely only while the screen is off (or during vblank), hence `ppu_off()` / `ppu_on_all()` around the write:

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

Position and text are hard-coded, on purpose: that is the smallest change that satisfies the test.

```
$ make podman && make test
...
== tests/hello.lua
PASS: nametable row 14 col 12 expected "HELLO" got "HELLO"
1 checks, 0 failed
ALL PASSED
```

The test passes, but running the ROM in the emulator shows a completely black screen:

![green, but the screen is blank](/img/nes_tdd/nes-tdd-2-blank.png)

The nametable only stores tile indices. What actually appears on screen depends on the graphics mapped to those indices, and our cartridge currently has an empty graphics ROM. The test passed, but nothing is visible.

## 🔴 RED: the pixels

To catch this, we need a test that inspects the pattern tables: the 8 KB of CHR-ROM holding the actual tile graphics. Each 8×8 tile uses a 2-bit-per-pixel (2BPP) planar format (8 bytes for bitplane 0 followed by 8 bytes for bitplane 1, totaling 16 bytes per tile). If we map tile indices directly to ASCII codes, the glyph for `H` starts at PPU address `72 * 16`. A visible glyph must have non-zero bytes in that range:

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

The test fails across all four characters because the CHR-ROM area is still unpopulated.

## 🔤 GREEN: a font in CHR-ROM

I do not want to draw glyphs by hand, and NES-ready fonts already exist as `.chr` files. I took `Alpha.chr` from the [nesdoug](https://nesdoug.com/) tutorial examples by Doug Fraker, the author of the `nesdoug` library we link against. It is released under the MIT licence: I copied the file and the licence text unchanged into `assets/`. Because it already maps tile indices directly to ASCII characters and fits the 8 KB graphics ROM budget, it requires no conversion.

To include these 8,192 bytes in the ROM section mapped by the llvm-mos linker script, an assembly file with a single directive is enough (`src/chr.s`):

```asm
.section .chr_rom,"a",@progbits
.incbin "assets/Alpha.chr"
```

The `Makefile` already compiles every `src/*.c`; it now takes `src/*.s` too:

```makefile
SRCS = $(wildcard src/*.c src/*.s)
```

The linker report changes from `chr_rom: 0 GB` to:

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

![HELLO, drawn with the font](/img/nes_tdd/nes-tdd-2-green.png)

Without `font.lua`, `hello.lua` would have stayed green indefinitely despite the missing graphics.

## 🔴 RED again

To force the code beyond hard-coded coordinates, we add a test expecting the same greeting at a different position. `tests/hello_again.lua` is a copy of `hello.lua` with `COL, ROW = 4, 6`, and it goes last in `TESTS`:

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

![HELLO at the old position only](/img/nes_tdd/nes-tdd-2-red.png)

The earlier tests still pass, but `hello_again.lua` fails because nothing was written to row 6, column 4. A few notes on how this is structured:

- `hello_again.lua` intentionally duplicates `hello.lua` for now, including the `printable` helper. Refactoring while tests are red risks introducing untracked failures; cleaning up duplication waits for a passing suite in part 3.
- The `Makefile` test loop aborts on the first failing test, keeping the feedback focused on one issue at a time.
- Reverting `src/main.c` confirms that `hello.lua` fails again as expected. A test that stays green without the code under test is useless.

## 📚 Credits

- [nesdoug](https://github.com/nesdoug/01_Hello): `Alpha.chr`, MIT licence, Copyright (c) 2018 Doug Fraker
- the NESdev wiki on [pattern tables](https://www.nesdev.org/wiki/PPU_pattern_tables) and their tile format

## ⏭️ Next

In [part 3](https://ilmanzo.github.io/post/en/test-driven-nes-development-part-3/), we will generalize the text routine to handle arbitrary screen coordinates, extract shared Lua helpers, and clean up the duplicated test code once we are back on green. From there, we will move on to sprites.
