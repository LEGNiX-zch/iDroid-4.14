# iDroid on Linux 4.14

Fork of [tiann/iDroid](https://github.com/tiann/iDroid) (GPL-3.0), exploring older vendor
kernels that lack `MAP_FIXED_NOREPLACE` (Linux 4.14 and below without the stable backport).

## Why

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

## The change

`kernel/vm.cpp`: probe the flag once; where it is missing, check `/proc/self/maps` and then
take the range with `MAP_FIXED`. `reserve_all()` runs before any thread of the guest exists,
so the check and the mapping cannot race.

The complete diff is in [`vm-414.patch`](vm-414.patch); the applied file is
[`kernel/vm.cpp`](kernel/vm.cpp).

## Status

The two helpers were run standalone on the 4.14 device above: the probe reports "not
supported", the `/proc/self/maps` check finds a mapped range and a hole correctly, and
`MAP_FIXED` returns the requested base. The file has not been compiled with the NDK yet
(no toolchain on that device), so a build is still needed before this is more than a patch.

Upstream context: [#1171](https://github.com/tiann/iDroid/pull/1171) lowered the floor to
Linux 4.19 for processors without pointer authentication; this change would let a 4.14 boot
on purpose rather than by luck.
