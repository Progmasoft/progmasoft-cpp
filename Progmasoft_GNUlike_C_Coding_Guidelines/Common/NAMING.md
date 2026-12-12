<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# 3. Naming

Names follow the GNU Coding Standards: lowercase words joined by underscores, and no prefix that encodes a type, a
scope or a pointer level. A module prefix says which module owns a public name.

## 3.1 Variables and parameters

- **Variables and parameters are `snake_case`**, at every scope: `user_count`, `max_count`, `call_count`.
- **No prefix says the scope, the storage or the pointer level.** `static`, `const`, `*` and `restrict` are visible in
  the declaration; the name says what the thing is for.
- **A Boolean says what it states**, with `is_`, `did_`, `can_` or `has_` where they fit: `is_ready`, `has_error`.
- **An output parameter is named for what it receives**, and its documentation says `@param[out]`:
  `size_t *copied_count`. A name that says the direction is not used.

## 3.2 Global state

Core C's rules apply unchanged
([Global state](../../Progmasoft_Core_C_Coding_Guidelines/Common/NAMING.md#32-global-state)): a public interface
declares no global variable, and an internal global that is not `static` is `const`.

## 3.3 Functions, types, constants and macros

- **Functions are `snake_case`**, `static` and `static inline` ones too.
- **The tags of `struct`, `union` and `enum` are `snake_case`.**
- **A `typedef` name is `snake_case` without a suffix.** The `_t` suffix is reserved by POSIX and is not used.
  A `struct` that callers see through a pointer is usually not given a `typedef`: `struct example_list *list`.
- **Enumerators are `UPPER_SNAKE_CASE`.**
- **Macros are `UPPER_SNAKE_CASE`**, and so are the parameters of a function-like macro.

## 3.4 Modules

**Every type, function, enumerator and macro of a public interface starts with the module's prefix**, the parts of the
module name in lowercase joined by underscores, or in uppercase for enumerators and macros:

```c
struct example_list
{
        size_t count;
};

enum example_list_status
{
        EXAMPLE_LIST_SUCCESS,
        EXAMPLE_LIST_FAILURE,
};

typedef void (*example_list_visit_fn) (int value);

#define EXAMPLE_LIST_MAX_VALUES 1024U

struct example_list *example_list_create (void);
```

- **A typedef of a function pointer ends in `_fn`.**
- **An internal function, type or enumerator needs no module prefix**; it may take one where the short name could
  collide. Every macro carries the prefix, internal ones as well.

## 3.5 What function names mean

Core C's table of verbs applies, written in `snake_case`: `example_list_create` / `example_list_destroy`,
`_init` / `_deinit`, `_is_`, `_set_`, `_try_`, `_find`, and the others
([What function names mean](../../Progmasoft_Core_C_Coding_Guidelines/Common/NAMING.md#36-what-function-names-mean)).
A getter needs no `get`: `example_list_count (list)`.

## 3.6 Files

- **A file is named for its module in lowercase, with the parts joined by underscores**: `example_list.h`,
  `example_list.c`, `example_list_builder.h`.
- **A directory is optional; when there is one, it is the first part of the module name**: `example/example_list.h`.
- **Includes use the same path**: `#include "example/example_list.h"`.
