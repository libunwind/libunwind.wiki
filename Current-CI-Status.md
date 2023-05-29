# Linux

Current Continuous Integration tests run on Ubuntu 20.04 using QEMU for cross-testing where required.  Failure counts as of 2023-05-26 are as follows.

|Target   |PASS  |SKIP |XFAIL |FAIL |TOTAL
|------   |---:  |---: |----: |---: |----:
|arm      |15    |1    |0     | 14  | 30
|armhf    |14    |1    |0     | 15  | 30
|aarch64  |29    |1    |2 (#512) |  0  | 32
|riscv64  |29    |1    |0     |  1  | 31
|ppc      |24    | 1   | 0    |  6  | 31
|ppc64    |18    |1    |0     | 12  | 31
|ppcle    |18    |1    |0     | 12  | 31
|s390x    |29    |1    |0     |  0  | 30
|mips     | 8    |1    |0     | 21  | 30
|mips64   | 5    |1    |0     | 24  | 30
|mipsel   |14    |1    |0     | 15  | 30
|mips64el | 5    |1    |0     | 24  | 30
|x86      |25    |0    |0     |  5  | 30
|x86_64   |36    |2    |0     |  0  | 38