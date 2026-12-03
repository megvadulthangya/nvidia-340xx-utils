# Harvest Index — 2026-12-03 19:05:42 

## TL;DR

- **State:** ❗1 failed · 🔍0 suspicious · ⚠0 warnings · ✅0 clean · 🚫10 not-built
- **🧪 Utils failures (mpatch debug):** 1 package(s) — [`340xx`](#-utils-build-failures-mpatch-debug) — see [Utils build failures](#-utils-build-failures-mpatch-debug) below
- **Action needed:** none — no actionable cross-build warnings
- **Since last run (`2026-11-27T01-07-23`):** ✅4 resolved · 🆕0 new · 🔀10 status changes

## 📊 Changes since 2026-11-27T01-07-23

### ✅ Resolved signatures (4)

- `warning: ignoring old recipe for target '<path>'`
- `warning: ignoring old recipe for target 'Module.symvers'`
- `warning: overriding recipe for target '<path>'`
- `warning: overriding recipe for target 'Module.symvers'`

### 🆕 New signatures (0)

_None._

### 🔀 Status changes (10)

- `340xx/normal/linux-next-nvidia-340xx`: ⚠ warnings → 🚫 not-built
- `340xx/normal/linux61-nvidia-340xx`: ⚠ warnings → 🚫 not-built
- `340xx/normal/linux612-nvidia-340xx`: ⚠ warnings → 🚫 not-built
- `340xx/normal/linux618-nvidia-340xx`: ⚠ warnings → 🚫 not-built
- `340xx/normal/linux66-nvidia-340xx`: ⚠ warnings → 🚫 not-built
- `340xx/normal/linux73-nvidia-340xx`: ⚠ warnings → 🚫 not-built
- `340xx/normal/linux74-nvidia-340xx`: ⚠ warnings → 🚫 not-built
- `340xx/rt/linux61-rt-nvidia-340xx`: ⚠ warnings → 🚫 not-built
- `340xx/rt/linux612-rt-nvidia-340xx`: ⚠ warnings → 🚫 not-built
- `340xx/rt/linux66-rt-nvidia-340xx`: ⚠ warnings → 🚫 not-built

### ➕ New builds (1)

- `340xx/utils`: nvidia-340xx-utils


## Overview

- **Diag root:** `/build/sources`
- **Harvest:**   `/build/harvest`
- **Branches:**  340xx
- **Builds:** 11 — ❗1 failed, 🔍0 suspicious, ⚠0 warn, ✅0 clean, 🚫10 not-built
- **Utils failures (mpatch debug):** 1 package(s)
- **Warning signatures:** 0 total — 0 actionable across multiple builds, 0 informational, 0 unique to one build
- **Suspicious signatures:** 0  ·  **integrity issues:** 0 builds  ·  **integrity notes:** 0 builds

## Legend

| Symbol | Status | Meaning |
|:------:|--------|---------|
| ❗ | failed     | make.log contains real errors — **blocker** |
| 🔍 | suspicious | no errors, but suspicious lines or integrity issues |
| ⚠  | warnings   | built, no errors, non-noise warnings to review |
| ✅ | clean      | built, no errors, only known noise |
| 🚫 | not-built  | no make.log at all |
| 🧪 | utils      | userspace utils failure, mpatch debug archived |

Per-build detail lives in the harvest tree, one directory per kernel: `00-header.txt`, `01-errors.txt`, `02-warnings.txt`, `03-noise.txt`, `04-suspicious.txt`, `summary.txt`.

The raw `make.log` is also archived in every build directory as `make.log.zst` (or `.gz` / plain).

## Status table

| # | Branch | Variant | Kernel | Driver | Status | Err | Clean (uniq/total) | Susp | Noise | Integ |
|---|--------|---------|--------|--------|:------:|----:|-------------------:|-----:|------:|:-----:|
| 1 | 340xx | normal | linux-next-nvidia-340xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 2 | 340xx | normal | linux61-nvidia-340xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 3 | 340xx | normal | linux612-nvidia-340xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 4 | 340xx | normal | linux618-nvidia-340xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 5 | 340xx | normal | linux66-nvidia-340xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 6 | 340xx | normal | linux73-nvidia-340xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 7 | 340xx | normal | linux74-nvidia-340xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 8 | 340xx | rt | linux61-rt-nvidia-340xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 9 | 340xx | rt | linux612-rt-nvidia-340xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 10 | 340xx | rt | linux66-rt-nvidia-340xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 11 | 340xx | utils | — | 340xx | ❗ failed | 0 | 0 / 0 | 0 | 0 |  |

## 🧪 Utils build failures (mpatch debug)

The userspace utils package failed to build. Because `mpatch` (or `mpatch-git`) was installed, it retried each failing patch in dry-run mode and produced, per patch, one `<patch>.patch.report.md` and one `<patch>.patch.stdout` under `src/mpatch-debug/`. Those artifacts are archived here (compressed the same way as raw make.logs).

| Branch | Package | mpatch-debug |
|:------:|---------|:-------------|
| `340xx` | `nvidia-340xx-utils` | [📁 open](340xx/nvidia-340xx-utils/mpatch-debug/) |

### 340xx / nvidia-340xx-utils

📁 [340xx/nvidia-340xx-utils/mpatch-debug/](340xx/nvidia-340xx-utils/mpatch-debug/)

- source: `/build/sources/nvidia-340xx-utils/src`
- mpatch-debug files found: 2
- harvested (compressed): 2

Harvested files:

- [`340-workqueue-tracking.patch.report.md.zst`](340xx/nvidia-340xx-utils/mpatch-debug/340-workqueue-tracking.patch.report.md.zst)
- [`340-workqueue-tracking.patch.stdout.zst`](340xx/nvidia-340xx-utils/mpatch-debug/340-workqueue-tracking.patch.stdout.zst)

## 🔁 Cross-build warning signatures

Warnings appearing in **more than one build**. Fixing the top signature fixes the most builds at once.

### 🎯 Actionable (driver source)

_None._

### ⚙️ Informational (build system / Makefile)

_None._

## 🧩 Unique to one build

Warnings in exactly **one** build. Usually kernel- or config-specific.

_No unique-to-one-build warnings._

## 🚫 Not built (no make.log)

- `340xx / normal / linux-next-nvidia-340xx`
- `340xx / normal / linux61-nvidia-340xx`
- `340xx / normal / linux612-nvidia-340xx`
- `340xx / normal / linux618-nvidia-340xx`
- `340xx / normal / linux66-nvidia-340xx`
- `340xx / normal / linux73-nvidia-340xx`
- `340xx / normal / linux74-nvidia-340xx`
- `340xx / rt / linux61-rt-nvidia-340xx`
- `340xx / rt / linux612-rt-nvidia-340xx`
- `340xx / rt / linux66-rt-nvidia-340xx`

---
_End of index. Per-build detail files live in the harvest tree._
