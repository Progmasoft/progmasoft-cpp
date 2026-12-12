<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# 1. Principles

Progmasoft GNUlike C Coding Guidelines are for C projects that want the layout and names of the
[GNU Coding Standards](https://www.gnu.org/prep/standards/), written in strict ISO C11 and built with the LLVM
toolchain. They are a sibling of
[Progmasoft Core C Coding Guidelines](../../Progmasoft_Core_C_Coding_Guidelines/Common/PRINCIPLES.md), not a replacement: a project chooses one of the two and names it in its contributing guide.

## 1.1 What they take from GNU, and what they change

From the GNU Coding Standards they take:

- the function name at the start of its line in a definition, with the return type on the line above;
- a space between a name and its `(`: `if (ready)`, `example_list_free (list)`;
- `snake_case` names, `UPPER_SNAKE_CASE` macros and enumerators, and no type prefixes in names;
- the `*` of a pointer next to the name: `int *values`.

They differ from the GNU Coding Standards in four ways:

- **The language is strict ISO C11**, compiled with `-std=c11 -pedantic-errors`. GNU extensions are not used
  ([C11](../C11/LANGUAGE.md)).
- **GCC is not required.** The code builds with any conforming C11 compiler; the reference toolchain is LLVM: clang,
  `clang-format`, `clang-tidy` and lld ([Tooling](TOOLING.md)).
- **Indentation is eight spaces, never tabs, and lines end by column 100.** Braces are placed as in Core C: on their own
  line, not indented, with `} else` and `} while` ([Formatting](FORMATTING.md)).
- **Documentation follows Core C's Doxygen rules**
  ([Comments and documentation](../../Progmasoft_Core_C_Coding_Guidelines/Common/COMMENTS-AND-DOCUMENTATION.md)).

## 1.2 GNUlike is not GNU99

Core C has a [GNU99](../../Progmasoft_Core_C_Coding_Guidelines/Gnu99/LANGUAGE.md) page. The two are opposite choices
and must not be confused:

- **GNU99** keeps Core C's layout and names and allows the GNU *extensions* of the language.
- **GNUlike** takes GNU's *layout and names* and forbids the extensions.

## 1.3 The chapters of Core C that apply

These guidelines write down only what differs from Core C. The other chapters of Core C apply unchanged, with every
name in their examples written by the rules of [Naming](NAMING.md):

- [Files and headers](../../Progmasoft_Core_C_Coding_Guidelines/Common/FILES-AND-HEADERS.md), except file names
  ([Naming](NAMING.md#36-files));
- [Control flow](../../Progmasoft_Core_C_Coding_Guidelines/Common/CONTROL-FLOW.md);
- [Declarations and initializers](../../Progmasoft_Core_C_Coding_Guidelines/Common/DECLARATIONS-AND-INITIALIZERS.md);
- [Preprocessor](../../Progmasoft_Core_C_Coding_Guidelines/Common/PREPROCESSOR.md);
- [Memory and ownership](../../Progmasoft_Core_C_Coding_Guidelines/Common/MEMORY-AND-OWNERSHIP.md);
- [Language](../../Progmasoft_Core_C_Coding_Guidelines/Common/LANGUAGE.md), for C11 only;
- [Comments and documentation](../../Progmasoft_Core_C_Coding_Guidelines/Common/COMMENTS-AND-DOCUMENTATION.md).

Where a chapter of these guidelines and a chapter of Core C disagree, these guidelines win.
