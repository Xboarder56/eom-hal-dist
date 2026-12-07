# EOM-HAL distribution

Precompiled Edge-o-Matic 3000 hardware abstraction layer for the firmware's `lib/eom-hal`
submodule. Builds are made from the `Xboarder56/eom-hal` sources (private) by its release
workflow, and each one is checked before it is published here.

This build: **2.4.1+xb.2.idf61** (branch `idf-6.1`, ESP-IDF 6.1). See `BUILD.json` for the source
commit, compiler, flags, file hashes and checks.

## Checks

Built from the same sources as the `idf-4.4` line, for ESP-IDF 6.1.1 (espressif32 @ 9.0.0, xtensa-esp-elf-gcc (crosstool-NG esp-15.2.0_20251204) 15.2.0). There is no Maus-Tec IDF 6.1 library to compare against, so this build is not bit-exact. CI checks that the HAL's frozen safety sources are unchanged, and links a test image that references every public HAL function twice: once against the sources (33/33 public HAL functions resolved) and once against this packaged library (33/33 public HAL functions resolved).

**This build has not run on a device yet.**

The objects were compiled with `CONFIG_FREERTOS_HZ=100` (the HAL's I2C and display timeouts depend on it); the firmware must use the same.

## Branches

| Branch | Contents |
| --- | --- |
| `idf-4.4` | ESP-IDF 4.4 builds (firmware 2.x, PlatformIO `espressif32 @ 5.3.0`), tags `v2.4.1+xb.N`. Older commits on this branch are Maus-Tec's original distribution |
| `idf-6.1` | ESP-IDF 6.1 builds (PlatformIO `espressif32 @ 9.0.0`), tags `v2.4.1+xb.N.idf61`. Older commits are Maus-Tec's `idf-v5` history |
| `main`, `idf-v5`, `eom3k2` | Maus-Tec's original distribution history, kept for reference |

## Using it

The firmware pins a commit or tag of this repository as `lib/eom-hal`. `library.json` links
`libeom-hal.a` with `-L. -leom-hal`, like Maus-Tec's distribution.

## Provenance

The sources were reconstructed from Maus-Tec's precompiled binary distribution, which
carries no license. These builds are for use with this firmware fork.
