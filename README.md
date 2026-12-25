# KISH VPN source releases

This repository publishes the complete corresponding-source packages for
distributed KISH VPN builds. Every build has its own
[release](https://github.com/floze-the-genius/KishVPN-Source/releases); the list
of the builds offered now, with archive checksums, is at
<https://kishv.top/source>.

Each release contains:

- the source archive (4.x: including all recorded git submodules; 5.x and
  native Android: including the mihomo core as linked);
- a detached SHA-256 checksum of the archive;
- the third-party notices, and a package manifest or dependency inventory;
- build instructions, in the release or inside the archive.

Verify an archive with `shasum -a 256 -c <archive>.sha256`.

The source packages are provided under `GPL-3.0-only` and the package-local
terms listed in the third-party notices. No warranty is provided.
