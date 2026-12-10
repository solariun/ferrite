# Ferrite: local spec

Local working spec for Ferrite 0.9.12 (commit `2852d9d`, cloned 2026-12-10 from github.com/solariun/ferrite).
The upstream normative spec is the Ferrite manual (FerriteFW/docs): a behaviour change there is a numbered rule
with a test naming it. This file records what the code does as cloned, how it is built and tested here, and every
local change. It is not part of upstream.

## 1. In plain words

Ferrite is free replacement firmware for the Radtel RT-950 Pro handheld radio. It is written in Rust on the
Embassy async runtime and runs on the radio's AT32F403A (Cortex-M4F). It keeps the stock bootloader and the
factory calibration, so the radio can always go back to stock.

- It listens on up to three slots (A, B, C) at once.
- It transmits only inside the selected region's amateur bands.
- It decodes APRS, FX.25, POCSAG, marine DSC, SSTV, SAME and DTMF on the radio itself.
- A PC or phone reaches it through the cable or Bluetooth: the link protocol, a VT100 terminal and a KISS TNC.
- The same UI and logic code runs in a PC simulator (window, headless, or WebAssembly), so most of it is tested
  without hardware.

## 2. Architecture

Each chip has exactly one owning task. Other tasks send it commands; owners announce events on one bus
(`firmware/src/chan.rs`, types in `ferrite_core::msg`).

```mermaid
flowchart TB
    subgraph HW[Hardware]
        BK[BK4829 x2]
        SI[SI4732]
        LCD[ST7789 display]
        SPI[W25Q SPI flash]
        KEYS[Keys and knob]
        GPSM[GPS module]
        BT[Bluetooth / cable]
    end
    subgraph TASKS[Firmware tasks]
        IN[Input sampler<br/>interrupt, highest]
        DSP[DSP<br/>interrupt]
        RAD[Radio<br/>interrupt]
        UI[UI<br/>thread, runs APRS too]
        ST[Storage<br/>thread]
        LNK[Link<br/>thread]
        GPS[GPS<br/>thread]
    end
    BUS{{Event bus}}
    KEYS --> IN
    BK --> RAD
    SI --> RAD
    LCD --- UI
    SPI --- ST
    BT --- LNK
    GPSM --> GPS
    IN & DSP & RAD & UI & ST & LNK & GPS <--> BUS
    subgraph CRATES[Crates shared with the simulator]
        APP[ferrite-app] --> FUI[ferrite-ui]
        APP --> CORE[ferrite-core]
        FR[ferrite-radio] --> CORE
        FR --> DRV[drivers]
        CORE --> DIGI[digimodes]
        STORE[ferrite-store]
    end
    TASKS --> CRATES
    SIM[sim / sim-web] --> CRATES
```

| Path | Role |
| --- | --- |
| `firmware/` | The image: start-up and safe state, HAL, board pins, tasks |
| `crates/ferrite-core` | Plain logic tested on the PC: messages, frequencies, transmit checks, flash map, link protocol, satellites |
| `crates/ferrite-ui` | Drawing layer and widgets |
| `crates/ferrite-app` | Screens, UI state machine, terminal (`src/term/`) |
| `crates/ferrite-radio` | Chip recipes: tuning, modes, squelch, transmit sequences |
| `crates/ferrite-store` | SPI-flash store, safe against a power cut at any byte |
| `drivers/` | BK4829, SI4732, ST7789, W25Q, keypad, NMEA, bus traits |
| `digimodes/` | uafsk, uaprs, ufx25, upocsag, udsc, usstv, udsp (all `no_std`, no heap) |
| `reader/`, `restorer/` | Read-only backup reader; restorer |
| `sim/`, `sim-web/` | The radio on the PC and in the browser, using the firmware's own code |
| `tools/` | Packing, flashing, size and fast-flash checks, UI and bench test runners |

## 3. Rules (as implemented)

Upstream rule IDs in brackets where the code names them.

### 3.1 Safety

- S-1. At power-on the transmitter is held off before anything else runs; a fault returns to that safe state.
- S-2. Never write factory calibration (SPI flash 0x00F000-0x00FFFF), the update area (0x300000 and up) or the
  MCU option bytes.
- S-3. The firmware image links at 0x08003000, at most 948 KB, ending below stock's marker sector at 0x080F0000.
  `tools/btf.py` and `tools/flash.py` check the same limit.
- S-4. Model tags sit at image offsets 0x3E0 and 0x7E0; the bootloader refuses to start an image whose tag differs.
- S-5. `tools/flash.py` refuses to flash Ferrite without a whole-chip backup.

### 3.2 Transmit [TX-1, TX-3, TX-4, TX-17, TX-20]

- T-1. Transmit only inside the region's bands (`crates/ferrite-core/src/txplan.rs`). The UI checks before keying;
  the Radio task checks again when it keys.

| Region | 2 m (MHz) | 1.25 m (MHz) | 70 cm (MHz) |
| --- | --- | --- | --- |
| US | 144-148 | 222-225 | 420-450 |
| Canada | 144-148 | 219-225 | 430-450 |
| Latin America | 144-148 | 220-225 | 430-440 |
| Australia | 144-148 | - | 420-450 |
| New Zealand, China | 144-148 | - | 430-440 |
| UK, Europe, Japan, Philippines, Other | 144-146 | - | 430-440 |

- T-2. 18-64 MHz: 17 m (18.068-18.168), 15 m (21.000-21.450), 12 m (24.890-24.990), 10 m (28.000-29.700)
  everywhere; 6 m 50-54 MHz in the Americas, Australia, New Zealand, Japan, China, Philippines; 50-52 MHz
  elsewhere.
- T-3. Always refused: 121.5 MHz, 243.0 MHz, 406.0-406.1 MHz, each +/-25 kHz.
- T-4. Refusal reasons: out of band, not calibrated, receive-only channel, busy lockout, and the others in
  `txplan::Refusal`. Remote PTT and VOX pass the same checks as a person's PTT.

### 3.3 Decoders

- D-1. One decoder runs at a time in a shared slot of at most 13 KB RAM, fed at 24 kHz.
- D-2. Slot occupants: AFSK (APRS and packet), DSC, SSTV (while its screen is open), ACARS (while its screen is
  open). POCSAG and DTMF use the BK4829's own modem and detector, outside the slot.
- D-3. ACARS frames are parsed, but its 2400 bit/s modem is not connected (ferrite#192).
- D-4. FT8/FT4 and WSPR are planned; the slot budget already holds them.

### 3.4 Link [LINK-1 to LINK-51]

- L-1. Frame = body COBS-encoded, then 0x00. Body = `type, seq, payload, crc16`, CRC-16/CCITT-FALSE
  (poly 0x1021, init 0xFFFF), little-endian.
- L-2. PC requests use types 0x01-0x7F; the radio answers each with `type | 0x80`, the same seq and a status byte
  first. Every frame is acknowledged.
- L-3. Optional LZSS compression per direction, byte-compatible with `tools/linkz.py`.
- L-4. Live View sends the whole UI state once, then sequence-numbered changes; a lost one triggers a full resend.

### 3.5 Terminal [TERM-1 to TERM-20]

- M-1. VT100, 80 x 24 or larger, over the cable. No screen buffer: rows are redrawn only when their hash changes.
- M-2. Never blocks: bytes in through `Term::feed`, rows out through `Term::poll`.
- M-3. Command line `:` and `dump`/`load`: a dump is a script of `set`, `zone`, `preset`, `ch`, `home` lines,
  each checked as the radio's editors check it and applied whole or not at all. Line buffer 256 bytes.

### 3.6 Build gates

- B-1. Code that runs per sample, per pixel or in interrupt context sits in zero-wait flash; `tools/slowcheck.py`
  fails the build otherwise.
- B-2. `tools/stackcheck.py` checks stack depth.
- B-3. Size growth is reported against a baseline commit; growth over the threshold prints a SIZE WARNING.

## 4. Build and test (this machine)

Environment: macOS, Apple Silicon.

| Part | Version | Source |
| --- | --- | --- |
| rustup | Homebrew, keg-only | `brew install rustup` |
| Rust | nightly-2026-10-01 (rustc 1.101.0-nightly), targets thumbv7em-none-eabihf, wasm32 | `rust-toolchain.toml` |
| just | 1.59.0 | `brew install just` |
| cargo-nextest | 0.9.152 (pin 0.9.151) | `cargo install --locked cargo-nextest` |
| Python | 3.12 in `.venv` | `python3.12 -m venv .venv`, `tools/requirements.txt` |
| ARM binutils | 2.47 | `brew install arm-none-eabi-binutils` |

PATH needed in every shell: `/opt/homebrew/opt/rustup/bin:$HOME/.cargo/bin`.

```bash
just test        # nextest host tests, drivers --all-features, Python tool tests
just image tx    # tools/mkbtf.sh tx -> target/ferrite-tx.ffw
just lint        # clippy, host and firmware, warnings as errors
cargo simw       # the radio in a window
```

### 4.1 Results, 2026-12-10

| Suite | Result |
| --- | --- |
| Host crates (`cargo nextest run`) | 2755 passed, 26 skipped (`#[ignore]`), 46 s |
| Drivers, all features | ok |
| Python tools | 46 passed (16 + 30) |
| Image `ferrite-tx` | 868.6 KB (fast 167.0 KB, slow 701.6 KB); slowcheck ok, stackcheck ok |
| `target/ferrite-tx.ffw` | 966,351 B, unsigned |

### 4.2 Open problems

- Size warning: +25.7 KB since `dbc9bf3f` (upstream growth, not a local change).
- `just doctor` reports nextest 0.9.152 vs pin 0.9.151 and system Python 3.9 vs 3.11 (the `.venv` has 3.12).
- The public test data (FerriteFW/testdata) is not cloned; tests that need it say skipped.
- Not flashed to a radio; nothing here is verified on hardware.

## 5. Decisions

| # | Decision | Reason | Rejected |
| --- | --- | --- | --- |
| L1 | rustup from Homebrew, not the rustup.rs script | Managed with the rest of the machine's tools; no edit to shell profiles | rustup.rs installer (writes `~/.zshrc`) |
| L2 | Keep nextest 0.9.152 | Tests pass; pin mismatch is cosmetic | Downgrade to 0.9.151 (no observed need) |
| L3 | `.venv` on Homebrew Python 3.12 | Tools need `tomllib` (3.11+); system Python is 3.9 | Upgrading system Python |
| L4 | This spec lives untracked in the clone | Upstream takes changes as issues, not forks (AGENTS.md) | Committing it to the repo |

## 6. Changelog

| Date | Change |
| --- | --- |
| 2026-12-10 | Spec created: as-built description of 0.9.12, local build/test setup and results, decisions L1-L4 |
