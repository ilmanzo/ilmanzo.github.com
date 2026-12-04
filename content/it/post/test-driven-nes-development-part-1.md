---
layout: post
title: "Sviluppo NES test-driven (1): rosso"
description: "Scrivere un gioco NES in C partendo dai test, con llvm-mos, nesdoug e script Lua dentro l'emulatore Mesen2"
categories: [programmazione, testing]
tags: [nes, retrogaming, c, lua, testing, tdd, llvm-mos, nesdoug, mesen, podman]
series: ["Test-driven NES development"]
series_order: 1
translationKey: test-driven-nes-development-part-1
author: Andrea Manzini
date: 2026-11-30
cover:
  image: "/img/nes_tdd/nes-famicom-hero.jpg"
  alt: "Console Nintendo Famicom con controller"
  caption: "Nintendo Famicom. Foto: Evan-Amos, pubblico dominio"
---

## 🎮 Perché testare un gioco per NES?

Durante la Hack Week 26 ho scritto [Hack to the Future](https://github.com/ilmanzo/hw26-hack-to-the-future), un endless runner per il Nintendo Entertainment System, in C. Una console del 1983 non ha debugger a cui attaccarsi, non ha `printf` e non ha framework di test. Ha però un emulatore: [Mesen2](https://github.com/SourMesen/Mesen2) integra un motore di scripting **Lua** (se vi serve un ripasso sul linguaggio, potete consultare i miei [precedenti post su Lua](/post/il-linguaggio-lua-01/)) e una modalità headless `--testRunner`, quindi uno script può avviare la ROM, premere i tasti, leggere RAM, VRAM e memoria degli sprite, e uscire con un codice di stato. Per un test basta e avanza.

Il gioco è arrivato ad avere una decina di file di test Lua, e mi hanno salvato più volte (un drone che non colpiva mai il giocatore fermo, una HUD che scorreva insieme al campo di gioco...). In questa serie ricostruisco l'idea da zero, nel programma più piccolo possibile, seguendo il classico ciclo **red-green-refactor**:

1. 🔴 scrivi un test, guardalo fallire
2. 🟢 scrivi il minimo codice che lo fa passare
3. 🔵 fai pulizia, con i test come rete di sicurezza

Obiettivo della serie: uno sprite che si muove con il d-pad. Poca roba, ma tocca video, memoria e input. Oggi: gli strumenti, il progetto vuoto e il primo test che fallisce.

<!--more-->

## 🕹️ Cosa ti dà il NES (e com'era nel 1985)

I numeri sono il motivo per cui i test contano. Il NES (Famicom in Giappone) è costruito attorno a un Ricoh 2A03, un derivato del 6502 a circa 1,79 MHz, più un chip video separato, la PPU. Questo è tutto il budget:

- **2 KB di RAM** per la CPU, e altri 2 KB di RAM video. Non 2 MB: kilobyte
- **un 6502 con 3 registri**: un accumulatore a 8 bit e due registri indice a 8 bit. Niente moltiplicazioni, niente divisioni, niente virgola mobile; un `int` in C è già un lusso
- **~30.000 cicli di CPU per frame**. Tutto quello che il gioco fa in un tick da 1/60 di secondo deve starci dentro, altrimenti il gioco rallenta
- **la PPU si può scrivere in sicurezza solo durante il vblank**, la breve pausa tra un frame e l'altro (circa 2.270 cicli). La tocchi nel momento sbagliato e lo schermo si sfasa
- **64 sprite, al massimo 8 per scanline**; il nono non viene disegnato. I giochi classici ci convivono facendo lampeggiare gli sprite di proposito, cambiando quali mandano alla PPU a ogni frame
- **256x240 pixel, 25 colori alla volta** da una palette fissa di circa 54, con attributi che colorano blocchi interi da 16x16 pixel
- **32 KB di codice e 8 KB di grafica** sulla cartuccia più semplice. I giochi più grandi montavano un chip *mapper* sulla cartuccia per cambiare banchi di memoria a runtime (il mio usa l'MMC3)

All'epoca quasi tutto era scritto a mano in assembly 6502. Non c'era `printf`, e i file `.nes` che oggi lanci in un emulatore non esistevano: gli studi usavano costosi kit di sviluppo, incidevano EPROM per provare il gioco sulla console vera e facevano debug con emulatori in-circuit e molta pazienza. Un bug nel timing di un frame poteva saltare fuori solo su una particolare scanline. Una suite di test? Ti serviva una seconda console e un collega molto comprensivo.

Noi siamo fortunati. Un emulatore è una console che puoi *scriptare*: esegue un frame, si ferma e ti lascia leggere i byte esatti che la PPU disegnerebbe. È questo che rende possibile oggi il test-driven development su questo hardware, con sopra un compilatore C moderno.

## 🧬 Cosa cambia rispetto al gioco

L'idea è nata da [Hack to the Future](https://github.com/ilmanzo/hw26-hack-to-the-future), il mio progetto per la Hack Week di openSUSE 26: Geeko, il camaleonte di openSUSE, corre fino a 88 MPH e poi buca i terminali entro un cronometro di 8 minuti. Lavorare su quella suite di test mi ha fatto venire voglia di scrivere un programma al contrario, partendo dai test. L'impostazione qui è la stessa (llvm-mos, neslib, Mesen2, Lua), ridotta al programma più piccolo che insegni comunque qualcosa, con tre differenze che vale la pena conoscere se confronti i due repository:

- **NROM, non MMC3.** Nessun bank switching, 32 KB di codice, 8 KB di grafica. La cartuccia resta fuori dalla storia
- **rosso e broken sono codici di uscita diversi.** Il `make test` del gioco si ferma al primo errore; qui il Makefile distingue "un check è fallito" da "l'harness non è riuscito a decidere", perché in un tutorial è il secondo caso a mentirti
- **una libreria di helper ridotta.** Niente tabella dei simboli letta dal file di label, niente introspezione dell'APU, niente helper di gameplay: solo il necessario per leggere la memoria, premere i tasti e fare uno screenshot

## 🧰 Gli strumenti

- [llvm-mos](https://llvm-mos.org/): un compilatore C moderno basato su LLVM per il 6502. Il suo SDK include `neslib` e `nesdoug`, le librerie C più usate per programmare NES. Questa parte usa `neslib`; `nesdoug` entra in scena nella parte 2
- un container [Tumbleweed](https://get.opensuse.org/tumbleweed/), così sull'host non installi nessun compilatore o libreria
- [Mesen2](https://github.com/SourMesen/Mesen2/releases), installato sull'host: l'emulatore che esegue i test. Fissa la versione che usi e annotala: l'API Lua e `--testRunner` fanno parte del tuo harness di test, e tra una release e l'altra cambiano
- `make`, `podman`

Tutto il codice è in [nes-tdd-demo](https://github.com/ilmanzo/nes-tdd-demo), un branch per ogni parte: questa parte è il branch [`part-1`](https://github.com/ilmanzo/nes-tdd-demo/tree/part-1). Scaricalo con `git clone -b part-1 https://github.com/ilmanzo/nes-tdd-demo` e segui passo passo.

## 🐳 Il container

Il compilatore vive in un container, fissato per versione e checksum:

```dockerfile
FROM registry.opensuse.org/opensuse/tumbleweed

ARG LLVM_MOS_VERSION=v23.3.0
ARG LLVM_MOS_SHA256=9f694497bc93a7c876d8c62325c7d74e7860346d80fbcd0555e19ba6856658c8

RUN zypper --non-interactive install --no-recommends make tar xz curl libstdc++6 \
 && zypper clean -a \
 && curl -fsSL -o /tmp/llvm-mos.tar.xz \
    https://github.com/llvm-mos/llvm-mos-sdk/releases/download/${LLVM_MOS_VERSION}/llvm-mos-linux.tar.xz \
 && echo "${LLVM_MOS_SHA256}  /tmp/llvm-mos.tar.xz" | sha256sum -c - \
 && mkdir /opt/llvm-mos \
 && tar -xJf /tmp/llvm-mos.tar.xz -C /opt/llvm-mos --strip-components=1 \
 && rm /tmp/llvm-mos.tar.xz

ENV PATH=/opt/llvm-mos/bin:$PATH
WORKDIR /src
```

`make podman` costruisce l'immagine ed esegue `make` dentro, con la directory del progetto montata (e la ROM di tua proprietà, grazie a `--userns=keep-id`):

```makefile
CC = mos-nes-nrom-clang
CFLAGS = -Oz -flto -ffunction-sections -fdata-sections -Isrc
LDFLAGS = -flto -Wl,--gc-sections -Wl,--print-memory-usage -lneslib -lnesdoug
TARGET = nes-tdd-demo.nes
SRCS = src/main.c
HEADERS = $(wildcard src/*.h)
TESTS = tests/hello.lua

$(TARGET): $(SRCS) $(HEADERS)
	$(CC) $(CFLAGS) $(SRCS) -o $(TARGET) $(LDFLAGS)

podman:
	podman build -t llvm-mos-demo -f Containerfile .
	podman run --rm --userns=keep-id -v "$(CURDIR)":/src:Z llvm-mos-demo make

.PHONY: podman test
```

`mos-nes-nrom-clang` punta al layout di cartuccia più semplice, NROM: 32 KB di codice, 8 KB di grafica, nessun bank switching. Oltre alla ROM il linker scrive un **file di label** (`nes-tdd-demo.mlb`) che mappa ogni variabile C al suo indirizzo in RAM. Ricordatelo, ci servirà quando i test dovranno leggere le variabili per nome.

## 🧱 Il progetto vuoto

Il programma del primo commit: parte, imposta una palette, accende il video e poi aspetta il frame successivo, per sempre. Non disegna niente.

```c
#include <neslib.h>

static const unsigned char palette[16] = {
    0x0f, 0x00, 0x10, 0x30,
    0x0f, 0x01, 0x11, 0x31,
    0x0f, 0x06, 0x16, 0x26,
    0x0f, 0x09, 0x19, 0x29
};

int main(void) {
    pal_bg(palette);
    ppu_on_all();

    while (1) {
        ppu_wait_nmi();
    }

    return 0;
}
```

```
$ make podman
...
         prg_rom:         32 KB        32 KB    100.00%
             ram:          32 B       1536 B      2.08%
[SUCCESS] Built nes-tdd-demo.nes for NES NROM
```

Compila. Sull'emulatore mostra uno schermo nero:

![the blank screen](/img/nes_tdd/nes-tdd-1-red.png)

## 🧪 Prima il test

Come fa uno script Lua a vedere "lo schermo"? Il NES non ha framebuffer: l'immagine la costruisce la PPU (il chip video) a partire dalle *tile*. Una griglia 32x30 chiamata **nametable** dice quale tile va dove, e Mesen espone la memoria della PPU agli script. Se scriviamo testo con un font in cui il numero di tile coincide con il codice ASCII, "HELLO" sullo schermo significa i byte `48 45 4C 4C 4F` nella nametable. Quel font non esiste ancora: la parte 1 non scrive nemmeno una tile, quindi il check qui sotto non può passare finché la parte 2 non disegna il saluto. Ed è esattamente il punto. L'helper per leggere la nametable:

```lua
local NT_BASE, NT_COLS = 0x2000, 32
T.PPU = emu.memType.nesPpuMemory    -- pattern tables at $0000, nametable A at $2000
function T.nt_text(col, row, len)
  local c = {}
  for i = 0, len - 1 do
    c[#c + 1] = string.char(emu.read(NT_BASE + row * NT_COLS + col + i, T.PPU))
  end
  return table.concat(c)
end
```

Il resto dell'harness, `tests/lib.lua` (un centinaio di righe), ha qualche altro helper: `T.wait(n)` per lasciar passare n frame, `T.press(buttons, n)` per tenere premuto il d-pad, `T.check` per contare i fallimenti, `T.shot` per fare uno screenshot e `T.run`, che esegue il test come coroutine, un passo per frame video, con un watchdog. Il processo esce con stato 0 se tutti i check sono passati, 1 se uno è fallito, 2 in caso di errore nello script. Quel codice di uscita è quello che vedranno `make` e la tua CI.

Ora il test. La nostra "feature" è: *il gioco saluta il giocatore*. Dopo dieci frame, "HELLO" deve essere sullo schermo alla colonna 12, riga 14:

```lua
local T = dofile((os.getenv("ROOT") or ".") .. "/tests/lib.lua")

local function printable(s)
  return (s:gsub("[^ -~]", function(c)
    return string.format("\\x%02x", c:byte())
  end))
end

T.run(function()
  T.wait(10)
  local COL, ROW = 12, 14
  local got = T.nt_text(COL, ROW, 5)
  local msg = string.format('nametable row %d col %d: expected "HELLO", got "%s"', ROW, COL, printable(got))
  T.check(got == "HELLO", msg)
  T.shot("hello")
end, 60)
```

`make test` lo lancia con l'emulatore headless:

```makefile
MESEN ?= $(HOME)/.local/opt/mesen2/Mesen
MESEN_PRELOAD ?= /usr/lib64/libstdc++.so.6

test:
	@test -n "$(TESTS)" || { echo "TESTS is empty: no test would run"; exit 2; }
	@test -f $(TARGET) || { echo "build $(TARGET) first"; exit 1; }
	@! find src -type f -newer $(TARGET) | grep -q . || { echo "$(TARGET) is older than its sources: rebuild (make podman)"; exit 1; }
	mkdir -p tests/out
	@for t in $(TESTS); do \
		echo "== $$t"; \
		ROOT=$(CURDIR) LD_PRELOAD=$(MESEN_PRELOAD) timeout 300 $(MESEN) --testRunner \
			--nes.port1.type=NesController --debug.scriptWindow.allowIoOsAccess=true \
			$(TARGET) $$t; rc=$$?; \
		if [ $$rc -eq 1 ]; then echo "RED: $$t has failing checks"; exit 1; \
		elif [ $$rc -ne 0 ]; then echo "BROKEN: $$t (runner exit $$rc), not a red"; exit 2; fi; \
	done
```

Qualche flag merita una spiegazione: `--nes.port1.type=NesController` infila un controller standard nella porta 1 (ci servirà nella parte 3), `allowIoOsAccess` permette allo script di leggere il file di label e scrivere gli screenshot, `ROOT` dice allo script dove sta il progetto (la working directory dell'emulatore non è la nostra). L'help di Mesen2 elenca lo script prima della ROM, `--testRunner [lua script] [rom file]`, ma gli argomenti posizionali vengono smistati per estensione, quindi funzionano in entrambi gli ordini.

`LD_PRELOAD` aggira un abort `std::bad_cast` dentro `MesenCore.so` con la `libstdc++` di sistema, che ho incontrato su openSUSE: toglilo se la libreria della tua distribuzione va bene, e con una build statica non ti serve affatto.

Il `Makefile` si rifiuta anche di partire se un sorgente è più recente della ROM: un test contro una ROM vecchia è peggio di nessun test. Il primo controllo merita una riga: con `TESTS` vuoto il ciclo non eseguirebbe niente e `make` uscirebbe con 0, una suite verde senza test dentro.

## 🔴 ROSSO

Un po' di vocabolario, valido per tutta la serie. Un **check** è una singola asserzione; un **test** è un file Lua; la **suite** è l'insieme dei test, eseguita da `make test`. La suite è **rossa** quando un check fallisce, **verde** quando passano tutti, e **broken** quando non riesce a dare un verdetto (errore di build, ROM mancante, crash del runner, timeout). Broken non è rosso: un refuso in un test non deve mai passare per un primo passo riuscito, per questo il Makefile stampa `RED` o `BROKEN` ed esce con codici diversi. Un'eccezione da dichiarare: il watchdog dentro `T.run` produce un check fallito quando un test si blocca, quindi un ciclo infinito nel gioco si presenta come rosso, non come broken.

Ora si esegue:

```
$ make podman && make test
mkdir -p tests/out
== tests/hello.lua
FAIL  nametable row 14 col 12: expected "HELLO", got "\x00\x00\x00\x00\x00"
1 check, 1 failed
1 FAILED
RED: tests/hello.lua has failing checks
make: *** [Makefile:47: test] Error 1
```

**Rosso.** Il fallimento è esattamente quello che ci aspettiamo: la nametable è piena di zeri, nessuno ha scritto il saluto. Due dettagli contano:

- il test fallisce *per il motivo giusto*. Un test che non è mai fallito non dimostra niente; uno che fallisce per un refuso nel test stesso dimostra ancora meno. Ho controllato con una patch usa e getta che scrivere "HELLO" con `vram_adr` + `vram_write` fa diventare il test verde, poi l'ho buttata
- il messaggio di fallimento dice cosa ci si aspettava e cosa si è trovato. Quando questo gira in CI alle 3 di notte, quella riga è tutto quello che avrai

## 📚 Crediti e letture

- il [wiki di NESdev](https://www.nesdev.org/wiki/PPU_programmer_reference) è il riferimento per tutto quanto sopra: [nametable](https://www.nesdev.org/wiki/PPU_nametables), [palette](https://www.nesdev.org/wiki/PPU_palettes), [OAM](https://www.nesdev.org/wiki/PPU_OAM) e il suo limite di 8 sprite per linea, [NROM](https://www.nesdev.org/wiki/NROM)
- la [referenza dell'API Lua di Mesen2](https://www.mesen.ca/docs/apireference.html) documenta `emu.read`, `emu.write`, `emu.stop` e le callback su cui è costruito l'harness
- la mia [serie di articoli sul linguaggio Lua](/post/il-linguaggio-lua-01/) se volete rispolverare la sintassi e le basi del linguaggio
- [llvm-mos](https://llvm-mos.org/) include `examples/nes` nell'SDK: programmi piccoli che vale la pena compilare e leggere
- [nesdoug.com](https://nesdoug.com/) e l'header `neslib` nell'SDK per il lato C della programmazione NES

## ⏭️ Prossimo episodio

Nella [parte 2](https://ilmanzo.github.io/post/it/test-driven-nes-development-part-2/) faremo passare questo test con il codice più stupido possibile, e poi scriviamo il test successivo che fallisce: lo stesso saluto in un'altra posizione, per uscire dal trucco hard-coded.
