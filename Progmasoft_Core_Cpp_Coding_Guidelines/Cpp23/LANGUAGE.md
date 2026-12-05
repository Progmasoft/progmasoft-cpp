<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# C++23

C++23 is for an application, or a library used inside one product, whose pinned toolchain implements every C++23
feature the project uses, in the compiler and in the standard library. A C++23 project follows every chapter of
[Common](../Common/PRINCIPLES.md), every rule of the [C++20 page](../Cpp20/LANGUAGE.md), and the rules below, which use
what C++23 adds. The table at the end gives the C++20 form of each of them.

## Building

- The compiler flag is `-std=c++23`, and `/clang:-std=c++23` with `clang-cl`, next to the
  [flags](../Common/TOOLING.md#flags) every project uses.
- The [clang-format profile](../Common/FORMATTING.md#the-profile) says `Standard: Latest`; clang-format has no
  `c++23` value.
- No compiler extensions: `-Wpedantic` is on.
- A feature the pinned standard library does not implement yet is not used, even when the compiler accepts it. Raising
  the pin to get one is its own change, as [Versions](../Common/TOOLING.md#134-versions) says.

## Errors

- **`Expected<T>` is `std::expected<T, Error>`**, with the project's error type, and `Error` is
  `std::expected<void, Error>`. It replaces the backport or the type of the project's own that
  [Errors](../Common/ERRORS.md#72-expectedt-and-error) allows before C++23. The discipline of that chapter is unchanged:
  every result is checked, and a failure is returned with `std::unexpected`.
- **`and_then`, `transform` and `or_else`** chain steps that each can fail, where the chain is shorter than the checks it
  replaces. Two steps are clearer as two checks.
- **`std::unreachable()`** marks code that cannot run, behind an assertion that fires in debug builds, as
  [Errors](../Common/ERRORS.md) says.

## Printing

`std::print` and `std::println` write formatted text to a stream or to standard output, in place of `std::format`
followed by a separate write. Diagnostics still go through the project's sink.

## Classes

- **An explicit object parameter** (`this Self &&self`) replaces a pair or a quartet of overloads that differ only in
  `const` and reference qualifiers, and replaces CRTP where a base only needs the derived type of the object.
- **`static operator()`** for a function object that holds no state.
- **The multidimensional subscript operator**, `operator[](std::size_t row, std::size_t column)`, for a type that is
  indexed by more than one number.

## Compile-time code

`if consteval` in place of `std::is_constant_evaluated()`.

## Enumerations

`std::to_underlying(value)` in place of `static_cast<std::underlying_type_t<E>>(value)`.

## Ranges and containers

- **`std::ranges::to`** builds a container from a range: `std::ranges::to<std::vector>(names)`.
- **`views::enumerate`, `views::zip`, `views::adjacent`, `views::chunk`, `views::chunk_by`, `views::slide` and
  `views::join_with`** where they state the intent better than an index or a nested loop. The C++20 rule holds: a plain
  loop is better than a pipeline that needs a comment to explain.
- **`std::flat_map` and `std::flat_set`** for a small map or set that is built once and read often.
- **`std::mdspan`** for a parameter that reads a multidimensional array it does not own, as `std::span` is for one
  dimension.
- **`std::move_only_function`** for a stored callback that owns something that cannot be copied.

## Smaller features

- `auto(x)` for an explicit copy, where the copy matters to the reader.
- The `uz` suffix for a `std::size_t` literal: `0uz`.
- `std::byteswap` for byte order, next to `std::endian`.
- `contains` of `std::string` and `std::string_view`.
- `#elifdef` and `#elifndef` in the few places the guidelines allow conditional compilation.

## Not used

| Feature | Instead |
| --- | --- |
| `std::generator` and other coroutines | as in C++20: explicit state machines or callbacks, until a project adopts a coroutine library deliberately |
| `import std;` and other modules | headers, as in C++20 |
| `std::stacktrace` | the stack trace of the debugger or of the crash report; it is not available in every standard library yet |
| `[[assume]]` | an assertion; a wrong assumption is undefined behavior that no test reports |

## The C++20 form of the C++23 rules

A C++20 project writes this where the rules above use a C++23 feature:

| C++23 | C++20 |
| --- | --- |
| `std::expected` | a backport (`tl::expected`), `llvm::Expected`, or the project's own type |
| `and_then`, `transform`, `or_else` | the same member functions of the backport, or explicit checks |
| `std::unreachable()` | the project's unreachable macro, or `llvm_unreachable` |
| `std::print`, `std::println` | `std::format`, then a write |
| An explicit object parameter | the overloads written out; CRTP |
| `static operator()` | a non-static `operator() const` |
| A multidimensional subscript operator | `operator()(row, column)`, or a function such as `At(row, column)` |
| `if consteval` | `if (std::is_constant_evaluated())` |
| `std::to_underlying` | `static_cast<std::underlying_type_t<E>>` |
| `std::ranges::to` | a container constructed from the iterators of the range |
| `views::enumerate`, `zip`, `adjacent`, `chunk`, `chunk_by`, `slide`, `join_with` | a loop with an index, or the project's own view |
| `std::flat_map`, `std::flat_set` | a sorted `std::vector` with `std::ranges::lower_bound`, or `std::map` |
| `std::mdspan` | a `std::span` with the extents passed beside it |
| `std::move_only_function` | `std::function` over a shared owner |
| `auto(x)` | a named local copy |
| `0uz` | `std::size_t{0}` |
| `std::byteswap` | the project's byte-swap function |
| `std::string::contains` | `find(...) != npos` |
| `#elifdef`, `#elifndef` | `#elif defined(...)`, `#elif !defined(...)` |
