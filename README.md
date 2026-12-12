<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Progmasoft C/C++ Styles

Progmasoft C/C++ Styles holds the coding guidelines of Progmasoft for C and C++. They say how code is named, laid out,
structured and checked, and why, so that a reader can move between files and projects without relearning the
conventions each time.

| Guidelines | Languages | State |
| --- | --- | --- |
| [Progmasoft Core C++ Coding Guidelines](#progmasoft-core-c-coding-guidelines) | C++17, C++20, C++23 | written |
| [Progmasoft Core C Coding Guidelines](#progmasoft-core-c-coding-guidelines) | C11, GNU99 | written |
| [Progmasoft GNUlike C Coding Guidelines](#progmasoft-gnulike-c-coding-guidelines) | C11 | written |

They are written for anyone who wants a complete, opinionated rule set to adopt. Progmasoft's own C++ projects follow
them, among them [Catch3](https://github.com/Progmasoft/catch3) and [Tazelish](https://github.com/Progmasoft/tazelish).

## How to read them

Each rule is short and states what to do. Most come with the reason, because a rule whose reason is known can be
applied to a case it did not foresee. Examples show the preferred form first; a form marked **Avoid** shows what the
rule replaces.

The words follow [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) in spirit: **must** is a rule a review enforces,
**should** is the default that a good reason, written down next to the code, may override, and **may** is a choice
left to the author.

## Progmasoft Core C++ Coding Guidelines

The guidelines for C++17, C++20 and C++23, in `Progmasoft_Core_Cpp_Coding_Guidelines/`.

### Contents

| Chapter | Covers |
| --- | --- |
| [1. Principles](Progmasoft_Core_Cpp_Coding_Guidelines/Common/PRINCIPLES.md) | what the guidelines optimize for, and how to decide a case they do not cover |
| [2. Formatting](Progmasoft_Core_Cpp_Coding_Guidelines/Common/FORMATTING.md) | the `.clang-format` profile, and what formatting leaves to the author |
| [3. Naming](Progmasoft_Core_Cpp_Coding_Guidelines/Common/NAMING.md) | types, functions, variables, constants, namespaces, files, macros |
| [4. Files and headers](Progmasoft_Core_Cpp_Coding_Guidelines/Common/FILES-AND-HEADERS.md) | extensions, `#pragma once`, includes, file size, the order inside a file |
| [5. Language](Progmasoft_Core_Cpp_Coding_Guidelines/Common/LANGUAGE.md) | Language versions and features: `auto`, initialization, `const`, casts, integers, templates, lambdas |
| [6. Types and classes](Progmasoft_Core_Cpp_Coding_Guidelines/Common/TYPES-AND-CLASSES.md) | structs and classes, special members, inheritance, operators, enums |
| [7. Errors](Progmasoft_Core_Cpp_Coding_Guidelines/Common/ERRORS.md) | exception-free code, `Expected` and `Error`, invariants, fatal defects |
| [8. Ownership and memory](Progmasoft_Core_Cpp_Coding_Guidelines/Common/OWNERSHIP-AND-MEMORY.md) | RAII, smart pointers, views and their lifetimes, containers |
| [9. Comments and documentation](Progmasoft_Core_Cpp_Coding_Guidelines/Common/COMMENTS-AND-DOCUMENTATION.md) | Doxygen, what a comment is for, TODOs |
| [10. C interfaces](Progmasoft_Core_Cpp_Coding_Guidelines/Common/C-INTERFACES.md) | C11 headers, `extern "C"`, prefixes, ownership across the boundary |
| [11. Concurrency](Progmasoft_Core_Cpp_Coding_Guidelines/Common/CONCURRENCY.md) | threads, locks, atomics, thread-safety annotations |
| [12. Testing](Progmasoft_Core_Cpp_Coding_Guidelines/Common/TESTING.md) | unit tests, fuzzing, sanitizers, benchmarks |
| [13. Tooling](Progmasoft_Core_Cpp_Coding_Guidelines/Common/TOOLING.md) | compiler flags, the `.clang-tidy` profile, CI checks |

Each version has a page of its own with the rules that use its features:

| Version | Covers |
| --- | --- |
| [C++20](Progmasoft_Core_Cpp_Coding_Guidelines/Cpp20/LANGUAGE.md) | the default: concepts, designated initializers, defaulted comparisons, ranges, `std::span`, `std::format` |
| [C++23](Progmasoft_Core_Cpp_Coding_Guidelines/Cpp23/LANGUAGE.md) | when the pinned toolchain has it: every C++20 rule, plus `std::expected`, `std::print`, explicit object parameters, `std::ranges::to`, `std::flat_map`, `std::mdspan` |
| [C++17](Progmasoft_Core_Cpp_Coding_Guidelines/Cpp17/LANGUAGE.md) | for libraries used by other projects: the C++17 form of each C++20 rule, and the checks for later standards |

The guidelines are in `Progmasoft_Core_Cpp_Coding_Guidelines/`: `Common/` holds what applies to every version; `Cpp20/`,
`Cpp23/` and `Cpp17/` hold what applies to one (a C++23 project follows `Cpp20/` as well). [`index.json`](Progmasoft_Core_Cpp_Coding_Guidelines/index.json) lists every document
with its chapter and the versions it applies to, for tools that show or check the guidelines; its schema is
[schemastore.progmasoft.com/json/progmasoft-cpp-index.json](https://schemastore.progmasoft.com/json/progmasoft-cpp-index.json).

[Adopting the guidelines](ADOPTING.md) explains how a project points to them, which files it copies and how it
records a deviation. [Contributing](CONTRIBUTING.md) explains how to propose a change to a rule.

### The short version

- C++17, C++20 or C++23, formatted by the [clang-format
  profile](Progmasoft_Core_Cpp_Coding_Guidelines/Common/FORMATTING.md#the-profile), checked by the [clang-tidy
  profile](Progmasoft_Core_Cpp_Coding_Guidelines/Common/TOOLING.md#132-the-clang-tidy-profile) with every warning an
  error.
- `PascalCase` for types, functions and namespaces; `camelCase` for variables and parameters; `name_` for private data
  members; `kPascalCase` for constants and enumerators; `UPPER_SNAKE_CASE` for macros.
- Four spaces, braces on their own line, 80 columns, the return type on its own line.
- `.hpp` and `.cpp`; `.h` only for a C interface. `#pragma once`. Standard and third-party headers in `<>`, the
  project's own in `""`.
- No `using namespace`. No exceptions in libraries and tools: recoverable failures return `Expected<T>` or `Error`.
- Ownership is visible in the type: values and `std::unique_ptr` own, references and views borrow.
- Every public declaration has a `///` comment, in US English.
- Tests sit next to the code they test; sanitizers and fuzzers run in CI. The guidelines prescribe no test, fuzzing or
  benchmark framework, and no error library: it prescribes how they are used.

## Progmasoft Core C Coding Guidelines

The guidelines for C11 and GNU99, in `Progmasoft_Core_C_Coding_Guidelines/`. They are a style of their own, not the C
part of the C++ guidelines: a C interface of a C++ library follows the C++ guidelines, a C project follows these.

### Contents of the C guidelines

| Chapter | Covers |
| --- | --- |
| [1. Principles](Progmasoft_Core_C_Coding_Guidelines/Common/PRINCIPLES.md) | C11 or GNU99 and LLVM 23, how the rules are worded, what tools check and what review checks |
| [2. Formatting](Progmasoft_Core_C_Coding_Guidelines/Common/FORMATTING.md) | the `.clang-format` profile, and the forms it cannot produce |
| [3. Naming](Progmasoft_Core_C_Coding_Guidelines/Common/NAMING.md) | prefixes for scope, storage, pointers and parameters; modules; what function names mean |
| [4. Files and headers](Progmasoft_Core_C_Coding_Guidelines/Common/FILES-AND-HEADERS.md) | file and directory names, `#pragma once`, `extern "C"`, includes |
| [5. Control flow](Progmasoft_Core_C_Coding_Guidelines/Common/CONTROL-FLOW.md) | conditions, `return`, loops, `switch`, `goto` |
| [6. Declarations and initializers](Progmasoft_Core_C_Coding_Guidelines/Common/DECLARATIONS-AND-INITIALIZERS.md) | declarations, `typedef`, literals, initializers |
| [7. Preprocessor](Progmasoft_Core_C_Coding_Guidelines/Common/PREPROCESSOR.md) | conditions and macros |
| [8. Memory and ownership](Progmasoft_Core_C_Coding_Guidelines/Common/MEMORY-AND-OWNERSHIP.md) | ownership contracts, `malloc` and `realloc`, growing and freeing |
| [9. Language](Progmasoft_Core_C_Coding_Guidelines/Common/LANGUAGE.md) | choosing the version, what every version allows, `bool`, `restrict`, `volatile` |
| [10. Comments and documentation](Progmasoft_Core_C_Coding_Guidelines/Common/COMMENTS-AND-DOCUMENTATION.md) | comments, Doxygen and the order of its parts |
| [11. Tooling](Progmasoft_Core_C_Coding_Guidelines/Common/TOOLING.md) | the `.clang-tidy` profile, commands, what review checks |

Each version has a page of its own with the rules that use its features:

| Version | Covers |
| --- | --- |
| [C11](Progmasoft_Core_C_Coding_Guidelines/C11/LANGUAGE.md) | the default: `-std=c11 -pedantic-errors`, no extensions, `_Atomic`, `_Static_assert` and the other C11 features |
| [GNU99](Progmasoft_Core_C_Coding_Guidelines/Gnu99/LANGUAGE.md) | for code that joins a GNU99 codebase or uses GNU extensions: `-std=gnu99`, the GNU extensions, the GNU99 form of each C11 feature |

As in the C++ guidelines, `Common/` holds what applies to both versions, `C11/` and `Gnu99/` what applies to one.
[`index.json`](Progmasoft_Core_C_Coding_Guidelines/index.json) lists every document with its chapter and versions, in
the same form as the C++ index.

### The C guidelines in short

- ISO C11 with `-pedantic-errors`, no extensions but `#pragma once` and `extern "C"`; or GNU99 with the GNU
  extensions. Clang, `clang-format` and `clang-tidy` 23.
- Eight spaces, 100 columns, the return type on its own line, braces on their own line, and no braces around a body of
  one statement. `if(`, `return (value);`, `int* pValue`, `values[ index ]`.
- `camelCase` locals with `g`, `s` and one `p` per pointer level as prefixes (`gspUser`); parameters `aCount`,
  `aIn_pData`, `aOut_pResult`; functions and tags `PascalCase`; `typedef` `tPascalCase`; enumerators `kPascalCase`;
  macros `UPPER_SNAKE_CASE`; public names prefixed by their module, `Example_List_Create`.
- Files named after their module, `example/Example.List.h`.
- Ownership in names and contracts: `Create` and `Destroy`, `Init` and `Deinit`; `realloc` through a temporary pointer;
  no allocation of zero bytes; sizes checked for overflow.
- Every function documented with Doxygen, at its declaration and its definition.

## Progmasoft GNUlike C Coding Guidelines

The guidelines for C projects that want the layout and names of the [GNU Coding
Standards](https://www.gnu.org/prep/standards/), in `Progmasoft_GNUlike_C_Coding_Guidelines/`. They write down only
what differs from the Core C guidelines; Core C's other chapters apply unchanged, with names written in `snake_case`.
They are not Core C's GNU99 page: GNU99 keeps Core C's layout and allows the GNU extensions, GNUlike takes GNU's layout
and forbids them.

| Chapter | Covers |
| --- | --- |
| [1. Principles](Progmasoft_GNUlike_C_Coding_Guidelines/Common/PRINCIPLES.md) | what is taken from GNU, what differs from it, the Core C chapters that apply |
| [2. Formatting](Progmasoft_GNUlike_C_Coding_Guidelines/Common/FORMATTING.md) | the `.clang-format` profile, based on clang-format's `GNU` style |
| [3. Naming](Progmasoft_GNUlike_C_Coding_Guidelines/Common/NAMING.md) | `snake_case` names, module prefixes, file names |
| [4. Tooling](Progmasoft_GNUlike_C_Coding_Guidelines/Common/TOOLING.md) | clang, `clang-format`, `clang-tidy` and lld; commands |
| [C11](Progmasoft_GNUlike_C_Coding_Guidelines/C11/LANGUAGE.md) | the only version: `-std=c11 -pedantic-errors`, no GNU extensions, no required compiler |

### The GNUlike guidelines in short

- Strict ISO C11 with `-pedantic-errors`, no GNU extensions, no GCC requirement. Clang, `clang-format`, `clang-tidy`
  23 and lld.
- Eight spaces, never tabs, 100 columns. The return type on its own line in a definition, the function name at the start
  of the next. Braces as in Core C: on their own line, not indented, `} else`, no braces around a body of one statement.
- `if (`, `example_list_free (list)`, `return total;`, `int *values`, `values[i]`.
- `snake_case` variables, functions, tags and `typedef` names (no `_t`); `UPPER_SNAKE_CASE` enumerators and macros;
  public names prefixed by their module, `example_list_create`. Files `example/example_list.h`.
- Doxygen as in Core C.

## License

The text is licensed under [CC BY 4.0](LICENSE.md). The configuration files and code examples are dedicated to the
public domain under [CC0 1.0](LICENSES/CC0-1.0.md), so they can be copied into any project without credit.
The configuration files and code examples are also covered by the [Progmasoft Patent Grant 1.1](PATENTS.md): CC0 1.0
waives copyright, not patent rights.
