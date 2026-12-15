[![Automatic version updates](https://github.com/zopencommunity/clang-tidyport/actions/workflows/bump.yml/badge.svg)](https://github.com/zopencommunity/clang-tidyport/actions/workflows/bump.yml)

# clang-tidy

the llvm clang tidy tool

# Installation and Usage

Use the zopen package manager ([QuickStart Guide](https://zopen.community/#/Guides/QuickStart)) to install:
```bash
zopen install clang-tidy
```

# Building from Source

1. Clone the repository:
```bash
git clone https://github.com/zopencommunity/clang-tidyport.git
cd clang-tidyport
```
2. Build using zopen:
```bash
zopen build -vv
```

See the [zopen porting guide](https://zopen.community/#/Guides/Porting) for more details.

# Documentation


# Troubleshooting

## C++ sources: "This header can only be used with IBM z/OS C++"

clang-tidy ships the clang builtin headers but no C++ standard library headers.
Without them it falls back to the legacy XL C++ headers in `/usr/include`, which
reject clang. Point it at the libc++ headers of your IBM Open XL C/C++ (or C/C++
for Open Enterprise Languages) installation:

```bash
clang-tidy --extra-arg=-stdlib++-isystem/usr/lpp/IBM/cnw/v2r1/openxl/include/c++/v1 file.cpp -- -std=c++17
```

With a `compile_commands.json`, add the same `--extra-arg` to the `clang-tidy` (or
`run-clang-tidy -extra-arg=...`) invocation.

# Contributing
Contributions are welcome! Please follow the [zopen contribution guidelines](https://github.com/zopencommunity/meta/blob/main/CONTRIBUTING.md).
