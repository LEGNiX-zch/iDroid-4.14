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

The two helpers were run standalone on the 4.14 device above: the probe reports
"not supported", the `/proc/self/maps` check finds a mapped range and a hole
correctly, and `MAP_FIXED` returns the requested base. The file itself was not
compiled with the NDK here (no toolchain on that device) - a build on the usual
macOS/Linux setup is still needed.

With this, the setup check's `kernelMinVersion()` could allow 4.14 instead of
4.19 for processors without PAuth; probing at runtime, as here, would be better
than a version floor either way.
