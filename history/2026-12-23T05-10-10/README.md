# Harvest Index — 2026-12-23 05:10:10 

## TL;DR

- **State:** ❗0 failed · 🔍0 suspicious · ⚠10 warnings · ✅0 clean · 🚫0 not-built
- **Action needed:** none — no actionable cross-build warnings
- **Informational:** 4 build-system signature(s) — no driver fix needed
- **Since last run (`2026-12-23T04-38-51`):** ✅0 resolved · 🆕4 new · 🔀10 status changes

## 📊 Changes since 2026-12-23T04-38-51

### ✅ Resolved signatures (0)

_None._

### 🆕 New signatures (4)

- `warning: ignoring old recipe for target '<path>'`
- `warning: ignoring old recipe for target 'Module.symvers'`
- `warning: overriding recipe for target '<path>'`
- `warning: overriding recipe for target 'Module.symvers'`

### 🔀 Status changes (10)

- `340xx/normal/linux-next-nvidia-340xx`: 🚫 not-built → ⚠ warnings
- `340xx/normal/linux61-nvidia-340xx`: 🚫 not-built → ⚠ warnings
- `340xx/normal/linux612-nvidia-340xx`: 🚫 not-built → ⚠ warnings
- `340xx/normal/linux618-nvidia-340xx`: 🚫 not-built → ⚠ warnings
- `340xx/normal/linux66-nvidia-340xx`: 🚫 not-built → ⚠ warnings
- `340xx/normal/linux73-nvidia-340xx`: 🚫 not-built → ⚠ warnings
- `340xx/normal/linux74-nvidia-340xx`: 🚫 not-built → ⚠ warnings
- `340xx/rt/linux61-rt-nvidia-340xx`: 🚫 not-built → ⚠ warnings
- `340xx/rt/linux612-rt-nvidia-340xx`: 🚫 not-built → ⚠ warnings
- `340xx/rt/linux66-rt-nvidia-340xx`: 🚫 not-built → ⚠ warnings


## Overview

- **Diag root:** `/build/sources`
- **Harvest:**   `/build/harvest`
- **Branches:**  340xx
- **Builds:** 10 — ❗0 failed, 🔍0 suspicious, ⚠10 warn, ✅0 clean, 🚫0 not-built
- **Warning signatures:** 4 total — 0 actionable across multiple builds, 4 informational, 0 unique to one build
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
| 1 | 340xx | normal | 6.1.195-1-MANJARO | 340.108 | ⚠ warnings | 0 | 2 / 2 | 0 | 1 |  |
| 2 | 340xx | normal | 6.12.122-1-MANJARO | 340.108 | ⚠ warnings | 0 | 2 / 2 | 0 | 1 |  |
| 3 | 340xx | normal | 6.18.68-1-MANJARO | 340.108 | ⚠ warnings | 0 | 2 / 2 | 0 | 0 |  |
| 4 | 340xx | normal | 6.6.165-1-MANJARO | 340.108 | ⚠ warnings | 0 | 2 / 2 | 0 | 1 |  |
| 5 | 340xx | normal | 7.3.9-1-MANJARO | 340.108 | ⚠ warnings | 0 | 2 / 2 | 0 | 0 |  |
| 6 | 340xx | normal | 7.4.0-rc7-1-MANJARO | 340.108 | ⚠ warnings | 0 | 2 / 2 | 0 | 0 |  |
| 7 | 340xx | normal | 7.4.0-rc7-next-20261218-1-MANJARO | 340.108 | ⚠ warnings | 0 | 2 / 2 | 0 | 0 |  |
| 8 | 340xx | rt | 6.1.194-1-rt74-MANJARO | 340.108 | ⚠ warnings | 0 | 2 / 2 | 0 | 1 |  |
| 9 | 340xx | rt | 6.12.121-1-rt26-MANJARO | 340.108 | ⚠ warnings | 0 | 2 / 2 | 0 | 1 |  |
| 10 | 340xx | rt | 6.6.164-1-rt86-MANJARO | 340.108 | ⚠ warnings | 0 | 2 / 2 | 0 | 1 |  |

## 🔁 Cross-build warning signatures

Warnings appearing in **more than one build**. Fixing the top signature fixes the most builds at once.

### 🎯 Actionable (driver source)

_None._

### ⚙️ Informational (build system / Makefile)

| # | Builds | Hits | Signature | Branches |
|---|-------:|-----:|-----------|----------|
| 1 | 6 | 6 | `warning: ignoring old recipe for target '<path>'` | 340xx/normal, 340xx/rt |
| 2 | 6 | 6 | `warning: overriding recipe for target '<path>'` | 340xx/normal, 340xx/rt |
| 3 | 4 | 4 | `warning: ignoring old recipe for target 'Module.symvers'` | 340xx/normal |
| 4 | 4 | 4 | `warning: overriding recipe for target 'Module.symvers'` | 340xx/normal |

## 🧩 Unique to one build

Warnings in exactly **one** build. Usually kernel- or config-specific.

_No unique-to-one-build warnings._

---
_End of index. Per-build detail files live in the harvest tree._
