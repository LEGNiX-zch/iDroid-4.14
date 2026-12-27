kernel: take the guest range where MAP_FIXED_NOREPLACE is missing

`vm::reserve_all()` maps the guest's whole address range with
`MAP_FIXED_NOREPLACE` and treats any result other than the requested base as
fatal. That is right on Linux 4.17 and later, where the flag makes `mmap` fail
with `EEXIST` instead of replacing an existing mapping.

A vendor kernel older than 4.17 (a 4.14 without the stable backport, for one)
does not know the flag: it is silently ignored and the address is taken as a
hint, so `mmap` may return somewhere else. Boot then depends on the range
happening to be free, and when it is not, ikernel aborts with

    cannot reserve the guest range ...

Measured on a Xiaomi 21091116AC (MediaTek MT6833P, Linux 4.14.186), mapping a
page that is already mapped with the flag:

    free  addr=0x73e4779000 -> 0x73e4779000 errno=0
    busy  addr=0x73e4779000 -> 0x73e477c000 errno=0   (no EEXIST)

This probes for the flag once, and where it is missing checks `/proc/self/maps`
before taking the range with `MAP_FIXED`. `reserve_all()` runs before any thread
of the guest exists, so the check and the mapping cannot race.

The patch was rebuilt against v0.12.0 and built with the NDK in CI; on the
4.14 device the setup guide then passes the device check, the GPU check (via
PanVK) and the child-process and battery steps.

With this, the setup check's `kernelMinVersion()` could allow 4.14 instead of
4.19 for processors without PAuth; probing at runtime, as here, would be better
than a version floor either way.
