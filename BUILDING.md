# Building the beta

Public release: **v0.1.5b**. Internal source/build number: **0.128**.

The corresponding source archive preserves the workspace layout expected by the build scripts. It includes the custom menu sources, generated headers, original native helper sources and the adapted open-source renderer/loader dependencies. It excludes local console logs, saves, captured media, research dumps and credentials.

## Toolchain

- Linux / WSL; the development build used Ubuntu 24.04.
- Clang 18, LLD 18, GNU binutils, host C/C++ compilers and Python 3 with Pillow.
- The open-source [PS5 payload SDK](https://github.com/ps5-payload-dev/sdk), version 0.50, installed separately. Set `PS5_PAYLOAD_SDK` to its absolute directory if it is not under `work/sdk-v0.50/ps5-payload-sdk`.

From the extracted source root:

```sh
bash work/ghost-menu/build.sh
bash work/ghost-menu/verify.sh
```

The resulting combined payload is `work/ghost-menu/GHOST-Menu.elf`. Generated helper headers are included so the main build has the same inputs as the release. Individual `build-*.sh` scripts retain the source build paths for those helpers.

`prepare.py` intentionally retains the internal number 128 for renderer markers and transport identifiers. The public filename and release tag are `Mount-Yotei-v0.1.5b.elf` and `v0.1.5b`.

This beta's live verification covers the configuration listed in README.md. Building successfully does not establish compatibility with another game version or firmware.
