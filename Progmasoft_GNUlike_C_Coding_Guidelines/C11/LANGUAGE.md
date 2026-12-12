<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# C11

C11 is the only language version of these guidelines. A project follows every chapter of
[Common](../Common/PRINCIPLES.md) and the C11 rules of Core C's
[Language](../../Progmasoft_Core_C_Coding_Guidelines/Common/LANGUAGE.md) and
[C11](../../Progmasoft_Core_C_Coding_Guidelines/C11/LANGUAGE.md) pages.

## Building

- **Code compiles with `-std=c11 -pedantic-errors`**, next to the warnings of
  [Tooling](../Common/TOOLING.md#42-commands).
- **No GNU extensions**: no statement expressions, no `__typeof__`, no nested functions, no `__attribute__`, no
  zero-length arrays, no `{}` as an empty initializer. The two constructs every header uses, `#pragma once` and `extern "C"` behind
  `#ifdef __cplusplus`, are allowed as in Core C
  ([Language](../../Progmasoft_Core_C_Coding_Guidelines/Common/LANGUAGE.md#91-what-every-version-allows)).
- **No compiler is required.** Code that only one compiler accepts is a defect, even when that compiler is clang.

## Features

The C11 features are used as Core C's [C11 page](../../Progmasoft_Core_C_Coding_Guidelines/C11/LANGUAGE.md#features)
says: `_Atomic(Type)` with `<stdatomic.h>`, `_Thread_local`, `_Alignas`, `_Alignof`, `_Static_assert` with a message,
`_Generic` and `_Noreturn` where they mean something, and threads from `<threads.h>` or the platform.

```c
_Static_assert (EXAMPLE_LIST_MAX_VALUES <= SIZE_MAX / sizeof (int),
                "EXAMPLE_LIST_MAX_VALUES must fit in a size_t of bytes.");
```
