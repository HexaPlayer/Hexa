# libsoxr

Hexa's **Very High** resampling quality is the SoX Resampler Library, by Rob Sykes and
contributors: <https://github.com/chirlu/soxr>. This directory is here to meet the licence, not to
document Hexa.

## Licence

LGPL v2.1. The full text is in [COPYING.LGPL](COPYING.LGPL), and the library's own licence notice is
in [LICENCE](LICENCE).

## How Hexa uses it

Hexa calls libsoxr's public API through a small JNI shim and links it **as a shared library**
(`libsoxr.so`), the same way it carries the FFmpeg libraries. The APK ships `libsoxr.so` as its own
file under `lib/<abi>/`, so the library can be replaced without rebuilding Hexa.

The version Hexa builds is 0.1.3, unmodified apart from its `cmake_minimum_required` being raised
from 3.1 to 3.5, which CMake 4 requires. The source it is built from is vendored in Hexa's source
tree under `app/src/main/cpp/soxr`.

## Where the binary is

Each Hexa release carries the matching `libsoxr.so` for every shipped ABI as a release asset, named
`libsoxr-<abi>.so`. Those are the exact files from that release's APK.
