# Patches

The patches in this directory are applied to the clang-tidy sources (llvm-project) by `zopen build`.

Each patch has one of these labels:

- **Upstream**: a fix or feature that belongs in the upstream project; we want to send it there.
- **Port**: needed only for this z/OS port (zopen build, zoslib, packaging); it stays here.
- **z/OS 2.5**: needed while the port is built for z/OS 2.5 (`-mzos-target=zosv2r5`); the z/OS 3.1 headers have the missing definitions (with `-mzos-target=zosv3r1` and `_XPLATFORM_SOURCE`). Drop it when the port targets z/OS 3.1.
- **Compiler**: a workaround for IBM Open XL C/C++ 2.1 (clang 18), the compiler on our development LPAR, which has no C/C++ for Open Enterprise Languages 3 (OEL 3) yet. Check it with OEL 3 and drop it if it is no longer needed.
- **Check**: the reason is not documented or may be gone; check whether it is still needed.

| Patch | Label | What and why |
|---|---|---|
| `zos-codepage-io.patch` | Upstream | `llvm/lib/Support/AutoConvert.cpp` and `raw_ostream.cpp`: read and write files in their code page. Untagged files are sampled and read as ASCII/UTF-8 or IBM-1047; binary data is kept as it is; written files keep the tag (or the untagged code page) of the original; `_BPXK_AUTOCVT=ALL` no longer converts UTF-8 files; files are not truncated when the conversion fails. Write-only descriptors are not sampled (they keep the IBM-1047 default). |
| `FrontendOpenMP-tables-only.patch` | Upstream | New CMake option `LLVM_FRONTEND_OPENMP_TABLES_ONLY`: tools that only need the OpenMP directive and clause tables (clang-format, clang-tidy, clangd) link `LLVMFrontendOpenMP` without the OpenMPIRBuilder, so Analysis, TransformUtils, ScalarOpts and others are not built just for it. Shorter builds; not z/OS specific. |
| `TGLexer-O1.patch` | Compiler | Builds `llvm/lib/TableGen/TGLexer.cpp` with `-O1` on z/OS: Open XL 2.1 miscompiles the `TGLexer::LexToken()` loop at `-O2` and higher, and the tblgen tools hang on any record definition. |
| `VAListChecker-zos.patch` | Upstream | The `va_list` checker of the static analyzer (clang-tidy `clang-analyzer-*` checks) knows `__builtin_zos_va_start`, `__builtin_zos_va_copy` and `__builtin_zos_va_end`, which the z/OS headers use. Without it, the checker reports false `va_list` warnings on z/OS. |
