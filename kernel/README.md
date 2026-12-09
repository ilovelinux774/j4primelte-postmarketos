# j4primelte kernel build — fixed fuel gauge (quick-start at probe)

Status: **untested on device. Build-only artifact until explicitly approved.**

## What this is

A CI-built kernel for the Galaxy J4+ (j4primelte) from the geckyn
`lineage-17.1-64` branch (qualcomm CAF LA.UM.8.6-derived Linux 3.18.120,
arm64, the tree our LineageOS 17.1 / "medusa64-era" boot image is believed
to descend from — confirm with `uname -a` on the patient before flashing).

Behavioural change vs. upstream geckyn (only one):

> `kernel/patches/0001-s2mu005-fuelgauge-boot-quickstart.patch` —
> `s2mu005_restart_gauging()` once per probe in
> `drivers/battery_v2/s2mu005_fuelgauge.c`.

Plus two build-only patches (no behavioural change):

> `kernel/patches/0000-gcc-wrapper-python3.patch` — python2-era
> `scripts/gcc-wrapper.py` → python3 (Ubuntu 24.04 has no python2).
>
> `kernel/patches/0002-include-path-fixes.patch` — per-directory
> `ccflags-y`/`CFLAGS_*.o` `-I` flags for trees that include headers that
> live next to their sources (camera_v2, ais, net/ethernet/msm, ipa_v2/v3,
> soc/qcom, usb/gadget, msm_dba). Parent-level `ccflags-y` does NOT
> propagate into subdirectory compiles, so these are set per directory.
> Local repro (geckyn @ `a5ca5d0`, LOS gcc-4.9 toolchain) builds
> `Image.gz dtbs` cleanly with 0000–0002 applied.

Why: the Samsung s2mu005 fuel gauge driver **never persists learned
capacity anywhere** — not to the gauge's NV, not to a partition, not to
`/data`. Learned values (fullcaprep/CISD) live in RAM for the lifetime of
the running kernel. The OrangeFox screenshot showed SOC 76 → 62 after a
single quick-start (`batt_reset_soc` → `SEC_FUELGAUGE_CAPACITY_TYPE_RESET`
→ `s2mu005_restart_gauging`), proving the SOC jumps after boot are stale
learning, not hardware failure.

A boot-time quick-start re-derives SOC from open-circuit voltage on every
cold start instead of trusting whatever ASOC state the gauge woke up into —
the same register sequence Android's `*#0228#` quick-start performs.

## What this does NOT fix

- It does **not** make the learned capacity persistent. No such mechanism
  exists in this kernel/source; a "fix" here would be a fiction — we are
  not adding one.
- It does **not** protect against old being flashed, a bad LOS flash, or a
  dead boot chain (what killed the veteran). The kernel is not the failure
  domain of that event.
- It is **not** a flash clearance. Flashing any artifact from this build
  requires:
  1. heimdall dumps of BOOT/PARAM/PERSIST/EFS (read-only) **verified** by
     the user (non-zero exit codes, sensible sizes, sha256 recorded);
  2. the known-good rollback image `boot-37-KNOWN-GOOD-rollback.img`,
     SHA-256 `3ba9fa06e0d410dbd2e1f8e700090ab1eebc68f491a40dcfde53d805373ae80e`;
  3. explicit go-ahead on the flash step itself.

## Build route

`.github/workflows/build-kernel.yml` — runs on `pull_request` to `main`
(types opened/reopened/synchronize, paths `.github/workflows/**` or
`kernel/**`) and on `workflow_dispatch`.

Pinned inputs:

| Input | Value |
|---|---|
| Kernel repo | `geckyn/android_kernel_samsung_msm8917_64` |
| Kernel ref | `a5ca5d08ebbb559944e6661f54e7decdcd167bd6` (branch tip of `lineage-17.1-64` as of 2026-11-29) |
| Defconfig | `arch/arm64/configs/j4primelte_defconfig` (`CONFIG_LOCALVERSION` set to `-fgqs1`) |
| Toolchain | `LineageOS/android_prebuilts_gcc_linux-x86_aarch64_aarch64-linux-android-4.9` (shallow clone) |
| Host tools | `bc bison flex` from apt; host tools built with `HOSTCFLAGS="-O2 -fcommon"` (gcc ≥ 10 defaults break dtc's generated lexer/parser link) |
| Patches | `0000-gcc-wrapper-python3.patch`, `0001-s2mu005-fuelgauge-boot-quickstart.patch`, `0002-include-path-fixes.patch` (applied in that order) |
| Output | `Image.gz`, `.config`, `System.map`, `msm8917-sec-j4primelte-sea-open-r06.dtb`, `SHA256SUMS` |

Known build notes:

- `kernel/time/timeconst.h` needs `bc` (installed).
- `python2` does not exist in CI (Ubuntu 24.04) — `0000-…` ports the
  CAF gcc wrapper to python3 (decode of stderr bytes + print calls).
- If CI fails with exit 2, the runner uploads `source/build.log` as the
  `kernel-build-log-<run#>` artifact (GitHub keeps only the first 10
  error annotations, so the old `::error::` tail dump was useless).
  Fetch it with `gh run download <run-id>` to see the failing step.


## Deliberately NOT done

- No boot.img is packed in CI. Packing one needs a pmOS ramdisk (from the
  known-good boot image); we do not upload phone partition dumps to CI.
- No modules/`make modules_install` — the boot image test should keep all
  needed drivers built-in (as the downstream defconfig does: pronto,
  WCNSS CORE, sec_battery v2, fguage S2MU005, MFD_S2MU005 are `=y`).
- No persist/param/EFS anything, ever.

## Companion fix (userspace, belts and braces)

The same quick-start can be triggered without any kernel change:
write `1` to `/sys/class/power_supply/battery/batt_reset_soc` after boot
(packages in this overlay do this via an OpenRC service, see
`overlay/device/downstream/device-samsung-j4primelte/`).
Doing it in pmOS userspace works TODAY with the existing kernel; the kernel
patch is the permanent form, in case the OpenRC service never runs or the
p47 image is rebuilt.
