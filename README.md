# iDroid on Linux 4.14

Fork of [tiann/iDroid](https://github.com/tiann/iDroid) (GPL-3.0) that lets it run on
vendor kernels without `MAP_FIXED_NOREPLACE` (Linux 4.14 and below without the stable
backport), plus a small change so the setup guide accepts such a device.

Tested on a Xiaomi 21091116AC (MediaTek MT6833P, Mali-G57 MC2, Android 13, Linux 4.14.186).

## Releases

- [v0.12-4.14](https://github.com/LEGNiX-zch/iDroid-4.14/releases/tag/v0.12-4.14) — current:
  official v0.12.0 APK with only `libikernel.so` replaced (upstream v0.12.0 + this repo's
  `kernel/vm.cpp`), the setup checks bypassed, versionCode 1499, signed with
  `CN=iDroid Compat Patch`. Attachments: `iDroid-v0.12-compat.apk` and the built
  `ikernel-v0.12.0-4.14`.
- [backup-2026-12-19](https://github.com/LEGNiX-zch/iDroid-4.14/releases/tag/backup-2026-12-19)
  — older v0.10 (PanVK included) and v0.7 packages, emulator IPAs and logs.

The same APK is also in the private backup repo under
[`LEGNiX-zch/backup` release `idroid-v0.12-2026-12-26`](https://github.com/LEGNiX-zch/backup/releases/tag/idroid-v0.12-2026-12-26).

## How it is built

GitHub Actions, `.github/workflows/build-apk.yml` (workflow_dispatch, input `upstream_ref`):

1. clone upstream `tiann/iDroid` at the given tag (default `v0.12.0`);
2. copy this repo's `kernel/vm.cpp` over `src/kernel/vm.cpp`;
3. build `ikernel` with the NDK (29.0.14206865), upload it as an artifact.

Everything else (GPU libraries, PanVK, assets, Java app, Sileo) comes from the official
release APK: replace `lib/arm64-v8a/libikernel.so`, patch `Setup.kernelOk` /
`Setup.storageOk` to return true, bump versionCode, zipalign and sign with the same
keystore. The workflow run for v0.12.0 is
[51813818303](https://github.com/LEGNiX-zch/iDroid-4.14/actions/runs/51813818303).

## The 4.14 change

`vm::reserve_all()` maps the guest's whole address range with `MAP_FIXED_NOREPLACE` and
treats any result other than the requested base as fatal. That is right on Linux 4.17 and
later, where the flag makes `mmap` fail with `EEXIST` instead of replacing an existing
mapping.

An older kernel does not know the flag: it is silently ignored and the address is taken as
a hint, so `mmap` may return somewhere else. Boot then depends on the range happening to be
free.

Measured on a Xiaomi 21091116AC (MediaTek MT6833P, Linux 4.14.186), mapping a page that is
already mapped with the flag:

```
free  addr=0x73e4779000 -> 0x73e4779000 errno=0
busy  addr=0x73e4779000 -> 0x73e477c000 errno=0   (no EEXIST)
```

`kernel/vm.cpp`: probe the flag once; where it is missing, check `/proc/self/maps` and then
take the range with `MAP_FIXED`. `reserve_all()` runs before any thread of the guest exists,
so the check and the mapping cannot race.

The complete diff is in [`vm-414.patch`](vm-414.patch); the applied file is
[`kernel/vm.cpp`](kernel/vm.cpp). It applies unchanged to upstream v0.10 and v0.12.0.

## Status and limits

The setup guide passes on the 4.14 device with the patched kernel: device check, GPU check
(PanVK) and the child-process / battery steps. Upstream does not support 4.14 — Linux
4.19+ is still what it asks for — so this is an unofficial patch, and App Store's
"cannot connect" (#210) and Sileo/tweaks being experimental remain upstream behaviour.
