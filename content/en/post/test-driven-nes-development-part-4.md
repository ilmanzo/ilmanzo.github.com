---
layout: post
title: "Test-driven NES development (4): moving the sprite"
description: "Drawing the player sprite, driving its movement through controller inputs with TDD, refactoring into a clean player module, and looking back at the series"
categories: [programming, testing]
tags: [nes, retrogaming, c, lua, testing, tdd, llvm-mos, nesdoug, mesen, podman]
series: ["Test-driven NES development"]
series_order: 4
author: Andrea Manzini
date: 2026-12-08
---

## 🔁 Where we left

In [part 3](/post/test-driven-nes-development-part-3/) we generalised the greeting routine, extracted `T.check_text` into our Lua harness, and wrote `tests/sprite.lua` to check for the player sprite in OAM (Object Attribute Memory). The suite ended red because nothing was writing sprite data yet.

Today we finish the loop:

1. 🟢 satisfy `sprite.lua` by writing the sprite to OAM
2. 🔴 write `tests/movement.lua` expecting d-pad input to move the sprite
3. 🟢 poll the controller and update player coordinates
4. 🔵 refactor player state and rendering into a C module, give the sprite its own palette, and add an OAM helper in Lua
5. 🏁 review what TDD offers on 1983 hardware and where emulator tests hit their limits

The code is on branch [`part-4`](https://github.com/ilmanzo/nes-tdd-demo/tree/part-4) of [nes-tdd-demo](https://github.com/ilmanzo/nes-tdd-demo): `git clone -b part-4 https://github.com/ilmanzo/nes-tdd-demo`.

<!--more-->

## 🟢 GREEN: the sprite appears

The test expects tile 64 (`@` in `Alpha.chr`) at coordinates X=120, Y=112 in OAM.

In `neslib`, the CPU writes sprite data into a 256-byte RAM buffer (`OAM_BUF`). During vertical blanking (NMI), the hardware DMA channel copies those 256 bytes into PPU OAM in about 513 CPU cycles.

To make the test pass, we initialise the sprite palette and write the sprite on each frame:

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

`pal_spr(palette)` sets the sprite palette table at PPU `$3F10`. In the main loop, `oam_clear()` hides unused sprites off-screen at Y=255, and `oam_spr(x, y, tile, attr)` places the `@` character at (120, 112).

Rebuilding in the container:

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

RAM usage jumps from 32 bytes to 288 bytes, reflecting the 256-byte OAM shadow buffer allocated by `neslib`.

Running the suite confirms the sprite is now present in OAM:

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

![the sprite on screen](/img/nes_tdd/nes-tdd-4-sprite.png)

## 🔴 RED: moving with the d-pad

The next step is moving the character with the controller.

In [part 1](/post/test-driven-nes-development-part-1/) we configured the test runner with `--nes.port1.type=NesController`. In `tests/lib.lua`, the harness feeds inputs during `emu.eventType.inputPolled`:

```lua
emu.addEventCallback(function()
  local ok, err = pcall(function() emu.setInput(held, 0) end)
  if not ok then print("ERROR " .. tostring(err)); emu.stop(EXIT_ERROR) end
end, emu.eventType.inputPolled)
```

`T.press(buttons, n)` sets `held = buttons` for `n` frames, yields across frame updates, and clears the table.

Here is `tests/movement.lua`:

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

The test inserts `T.wait(2)` between releasing Right and pressing Left. NES games poll controller registers once per frame (60 Hz). If one direction is released on the exact frame another is pressed without an idle tick, edge-detection logic in game loops can miss the transition. An explicit release prevents inputs from bleeding into each other.

Add `tests/movement.lua` to `TESTS` in the `Makefile` and run `make test`:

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

The sprite starts at X=120. After 10 frames of holding Right, it is still at X=120 because nothing reads the controller yet.

## 🟢 GREEN: polling the controller

To satisfy the test, we store the player coordinates in variables and read controller port 0 with `nesdoug`'s `pad_poll(0)`:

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

`pad_poll(0)` reads port 1 (`$4016`), strobing the shift register and returning an 8-bit mask of active buttons (`PAD_A`, `PAD_B`, `PAD_SELECT`, `PAD_START`, `PAD_UP`, `PAD_DOWN`, `PAD_LEFT`, `PAD_RIGHT`).

Recompile and run the suite again:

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

Ten frames of holding Right pushed X from 120 to 130, and five frames of Left brought it back to 125. The emulator screen shows the sprite moving back and forth:

{{< video src="/img/nes_tdd/nes-tdd-4-movement.mp4" type="video/mp4" preload="auto" autoplay="true" loop="true" muted="true" >}}

## 🔵 BLUE: refactor under green

With all checks passing, three areas need cleanup:

1. `src/main.c` handles palettes, nametable writes, input polling, coordinates, and sprite drawing all in one place.
2. The sprite currently uses subpalette 0, sharing the same white color (`$30`) as the "HELLO" text.
3. Both `tests/sprite.lua` and `tests/movement.lua` read raw OAM offsets by computing `i * 4`.

### 1. Extracting the player module and adding color

In NES graphics, OAM byte 2 stores sprite attributes. Bits 0 and 1 select which of the four 3-color sprite subpalettes to apply.

Our palette table in `main.c` defines four groups:
- Subpalette 0: `$0f, $00, $10, $30` (greys and white, used by the background text)
- Subpalette 1: `$0f, $01, $11, $31` (blues)
- Subpalette 2: `$0f, $06, $16, $26` (reds, ending in coral red `$26`)
- Subpalette 3: `$0f, $09, $19, $29` (greens)

Setting attribute `2` draws the player sprite in coral red, separating it visually from the background text.

We move player state, attributes, and logic into `src/player.h` and `src/player.c`:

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
#define PLAYER_ATTR 2 // Subpalette 2: coral red ($26), distinct from white text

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

`src/main.c` now holds setup and a four-line loop:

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

Because the `Makefile` compiles `SRCS = $(wildcard src/*.c src/*.s)`, `player.c` is picked up automatically without editing build rules.

### 2. Extracting `T.oam(i)` in Lua

In `tests/lib.lua`, we add a helper that returns an OAM entry as a table:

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

`tests/movement.lua` simplifies to:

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

Rebuilding and running `make test`:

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

All five test files and ten checks pass in under two seconds.

Commenting out `player_update(pad);` in `main.c` immediately breaks `movement.lua` while keeping `sprite.lua`, `hello.lua`, and `font.lua` green, confirming the test suite still catches regressions.

## 🏁 The series in review

Over four articles, we built an NES program from an empty directory to a controllable character on screen, writing tests before code at every step.

| Part | Red test | Green code | Blue refactor |
|---|---|---|---|
| 1 | `hello.lua`: nametable has "HELLO" | Blank project boots, sets palette | - |
| 2 | `font.lua`: CHR has lit pixels; `hello_again.lua`: second position | Hard-coded write; import `Alpha.chr` via assembly | - |
| 3 | `hello_again.lua`: fails on hard-coded coords | `greet(col, row)` function | `T.check_text` extracted to `lib.lua` |
| 4 | `sprite.lua`: OAM has sprite; `movement.lua`: d-pad moves X | `oam_spr()`; `pad_poll(0)` + coordinate update | `player.c/h` module; `T.oam()` helper |

### What TDD gave us

Burning an EPROM or copying files to a flash cartridge takes minutes per change. Running `make test` checks the whole suite in two seconds, giving immediate feedback on memory layout and registers.

It also caught real hardware constraints. In part 2, `hello.lua` passed while the screen was pitch black, forcing us to inspect CHR memory with `font.lua` and understand how the PPU renders tiles.

During refactoring in parts 3 and 4, we rearranged Lua helpers and C files under a green suite with a concrete safety net when something broke.

### What emulator testing cannot do

An emulator Lua harness does not replace real silicon or manual playtesting:

- Sound registers ($4000 to $4017) can be asserted, but register writes do not tell you if a tune sounds right or glitches during channel multiplexing.
- Lua hooks fire per frame or per memory access. Verifying scanline precision for mid-frame PPU splits, like a pinned status bar above a scrolling field, is clumsy in script callbacks.
- A test can prove that holding Right for 10 frames shifts the sprite by 10 pixels, but it cannot evaluate whether controls feel responsive or sluggish. Game feel requires a physical controller.
- Visual edge cases such as sprite overflow (more than 8 sprites on a single scanline) or palette artifacting are obvious to the eye, but tedious to capture in memory assertions.

### Where to go from here

The same test-first cycle applies directly to next features:

- Screen bounds: hold Right for 200 frames, assert `x <= 248`, and add clamping in `player_update`.
- Vertical movement: handle Up and Down with checks on Y coordinates.
- Collision: place an obstacle tile in the nametable, walk the player onto it, and check that a health variable drops.

The full code for all four parts is in [nes-tdd-demo](https://github.com/ilmanzo/nes-tdd-demo) across branches `part-1` to `part-4`. For a complete game built on this setup with ten Lua test suites, see [Hack to the Future](https://github.com/ilmanzo/hw26-hack-to-the-future).
