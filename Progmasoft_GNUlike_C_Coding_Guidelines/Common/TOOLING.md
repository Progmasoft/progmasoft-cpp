<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# 4. Tooling

The reference toolchain is LLVM 23: clang, `clang-format`, `clang-tidy` and lld. No GCC is required; any conforming
C11 compiler builds the code ([C11](../C11/LANGUAGE.md#building)). The names of the binaries differ between
distributions, `clang-format-23` or `clang-format`, so check the version before relying on a result.

## 4.1 The clang-tidy profile

Core C's profile applies unchanged
([The clang-tidy profile](../../Progmasoft_Core_C_Coding_Guidelines/Common/TOOLING.md#111-the-clang-tidy-profile)):
checks that apply to C and find real bugs. A project that adds checks chooses them for C; `modernize-*` and the other
C++ groups report false positives on C code. Run `clang-tidy` with the real compiler arguments, preferably from
`compile_commands.json`.

## 4.2 Commands

```sh
clang-format --version
clang-format --style=file --dry-run --Werror example_list.c example_list.h
clang-tidy --version
clang-tidy example_list.c -- -std=c11 -I.
clang -std=c11 -pedantic-errors -Wall -Wextra -I. -fsyntax-only example_list.c
clang -fuse-ld=lld -o example example_list.o main.o
```

`-fuse-ld=lld` links with lld. A project that ships with another linker on some platform says so in its build files;
the code does not depend on the linker.

## 4.3 What review checks

Core C's list applies
([What review checks](../../Progmasoft_Core_C_Coding_Guidelines/Common/TOOLING.md#113-what-review-checks)), with the
names of [Naming](NAMING.md) and the forms of [What the tool leaves to you](FORMATTING.md#what-the-tool-leaves-to-you).
Review also rejects any GNU extension ([C11](../C11/LANGUAGE.md#building)).

## 4.4 References

- [GNU Coding Standards](https://www.gnu.org/prep/standards/), the layout and names these guidelines start from.
- [Clang-Format Style Options](https://releases.llvm.org/23.1.0/tools/clang/docs/ClangFormatStyleOptions.html), 23.1.0.
- [Clang-Tidy](https://releases.llvm.org/23.1.0/tools/clang/tools/extra/docs/clang-tidy/index.html), 23.1.0.
- [LLD](https://lld.llvm.org/).
