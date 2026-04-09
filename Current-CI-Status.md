# linux-gnu

The GNU runtime is the basis of most Linux distributions.

Current Continuous Integration tests run on Ubuntu 20.04 using QEMU for cross-testing where required.  Failure counts as of 2026-04-09 are as follows.

|Target   | PASS |SKIP |XFAIL     |FAIL |TOTAL
|------   |----: |---: |----:     |---: |----:
|arm      | 34   | 1   | 4        |  0  | 39
|armhf    | 34   | 1   | 4        |  0  | 39
|aarch64  | 40   | 1   | 0        |  0  | 41
|riscv64  | 36   | 1   | 0        |  0  | 37
|ppc      | 30   | 1   | 5 ([#562](https://github.com/libunwind/libunwind/issues/562)) |  2  | 38
|ppc64    | 27   | 2   | 0        | 10  | 39
|ppc64le  | 30   | 1   | 0        |  8  | 30
|s390x    | 33   | 1   | 0        |  2  | 36
|mips     | 14   | 1   | 0        | 21  | 36
|mips64   | 33   | 1   | 0        |  2  | 36
|mipsel   | 21   | 1   | 0        | 14  | 36
|mips64el | 33   | 1   | 0        |  2  | 36
|x86      | 36   | 0   | 1 ([#392](https://github.com/libunwind/libunwind/issues/392)) |  0 | 37
|x86_64   | 42   | 2   | 0        |  0  | 44

# linux-musl

The MUSL C runtime is the base of some alternative Linux distros such as Alpine Linux.

|Target   | PASS |SKIP |XFAIL     |FAIL |TOTAL
|------   |----: |---: |----:     |---: |----:
|aarch64  | 36   | 5   | 0        |  6  | 47
|ppc64le  |  -   | -   | -        |  -  | FTBFS
|riscv64  |  -   | -   | -        |  -  | FTBFS
|x86_64   | 31   | 2   | 0        | 11  | 44

# FreeBSD 14

Manually verified on FreeBSD 14.3. Failure counts as of 2026-04-09 are as follows.

|Target   | PASS |SKIP |XFAIL     |FAIL |TOTAL
|------   |----: |---: |----:     |---: |----:
|aarch64  | 42   | 0   | 0        |  3  | 45
|x86_64   | 42   | 0   | 0        |  0  | 42

# FreeBSD 15

Manually verified on FreeBSD 15.0 Failure counts as of 2026-04-09 are as follows.

|Target   | PASS |SKIP |XFAIL     |FAIL |TOTAL
|------   |----: |---: |----:     |---: |----:
|aarch64  | 43   | 0   | 0        |  2  | 45
|x86_64   | 42   | 0   | 0        |  0  | 42

# QNX 8.0

Manually verified on QNX 8.0. Failure counts as of 2026-04-09 are as follows.

|Target   | PASS |SKIP |XFAIL     |FAIL |TOTAL
|------   |----: |---: |----:     |---: |----:
|aarch64  | 32   | 0   | 0        |  2  | 34
|x86_64   | 27   | 0   | 0        |  0  | 27