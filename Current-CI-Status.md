# Linux

Current Continuous Integration tests run on Ubuntu 20.04 using QEMU for cross-testing where required.  Failure counts as of 2023-06-23 are as follows.

|Target   | PASS |SKIP |XFAIL     |FAIL |TOTAL
|------   |----: |---: |----:     |---: |----:
|arm      | 17   | 1   | 0        | 12  | 30
|armhf    | 15   | 1   | 0        | 14  | 30
|aarch64  | 29   | 1   | 2 ([#512](https://github.com/libunwind/libunwind/issues/512)) |  0  | 32
|riscv64  | 29   | 1   | 1 ([#519](https://github.com/libunwind/libunwind/issues/519)) |  0  | 31
|ppc      | 24   | 1   | 0        |  6 ([#562](https://github.com/libunwind/libunwind/issues/562)) | 31
|ppc64    | 19   | 1   | 0        | 11  | 31
|ppcle    | 18   | 1   | 0        | 12  | 31
|s390x    | 29   | 1   | 0        |  0  | 30
|mips     |  9   | 1   | 0        | 20  | 30
|mips64   |  5   | 1   | 0        | 24  | 30
|mipsel   | 16   | 1   | 0        | 13  | 30
|mips64el |  5   | 1   | 0        | 24  | 30
|x86      | 28   | 0   | 1 ([#392](https://github.com/libunwind/libunwind/issues/392)) |  1 ([#393](https://github.com/libunwind/libunwind/issues/393)) | 30
|x86_64   | 36   | 2   | 0        |  0  | 38

# FreeBSD 13

Manually verified on FreeBSD 13. Failure counts as of 2023-09-11 are as follows.

|Target   | PASS |SKIP |XFAIL     |FAIL |TOTAL
|------   |----: |---: |----:     |---: |----:
|x86_64   | 36   | 0   | 0        |  0  | 36

