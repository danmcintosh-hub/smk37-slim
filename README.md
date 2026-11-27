# SMK-37 Slim — web emulator

A browser emulator of a slimmed-down custom firmware for the M-VAVE SMK-37 Elite,
built by Daniel McIntosh with Muse. It runs in any modern Chrome/Edge browser:
no install, nothing to flash.

**Just open the Pages site for this repo, click once on the keyboard (browsers
require a click before sound can play), and play.**

## What this build is

A fork of [ChoralRoot](https://github.com/Quixotic7/ChoralRootFM1) (GPL-3.0),
trimmed to Daniel's rule that a few well-curated sounds beat many available
sounds. Of ChoralRoot's seven engines, only three remain:

- **FM6** — DX7-style FM (electric pianos, bells)
- **VA** — virtual analog (pads, strings, bass)
- **WHEEL** — tonewheel organ

Cut: FM TONE, CZ-1, P5 (Prophet), and GRAIN. Their engine numbers stay reserved
as retired engines, so saved sounds from them load as retired rather than
silently changing. The cuts freed ~150 KB of flash (99.9% → 73.7% full) and
~99 KB of the sound pool, making room for a future drums-on-pads build.

## First check

Hold **EDIT** and step through the engine picker: you should see exactly
FM6, VA, and WHEEL.

## What the emulator does not show

Pad/key feel and true velocity on the physical unit, LED brightness, real
JieLi CPU load, dual-core stability, and Bluetooth — those wait for a
hardware milestone. Nothing here has been flashed to a real unit yet, and
nothing gets flashed before a verified full flash backup (Phase 0).

## Credits and license

ChoralRoot by Quixotic7, built on Felucca's platform (Leo Kuroshita), with
engines from Melodee. SMK-37 port by genkigenki. GPL-3.0 — see the upstream
project for full license texts and credits. Firmware source lives in the
`daniel/smk37-slim` branch of our ChoralRoot fork (to be published here).
