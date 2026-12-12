<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# 2. Formatting

`clang-format` with the profile below does most of the layout. It starts from clang-format's `GNU` style and changes
the indentation, the line length and the braces. [What the tool leaves to you](#what-the-tool-leaves-to-you) lists the
rules it cannot apply.

## The shape of the code

```c
int
example_list_sum (const struct example_list *list)
{
        int total = 0;

        for (size_t i = 0; i < list->count; i++)
        {
                if (list->values[i] > 0)
                {
                        total += list->values[i];
                        list->positive_count++;
                } else if (list->values[i] == 0)
                        total += 1;
                else
                        total -= 1;
        }

        return total;
}

void
example_list_no_operation (void)
{ }
```

## 2.1 Indentation and lines

- **Indent by eight spaces. Tabs are forbidden**, for indentation and for alignment.
- **Code and comments end by column 100.**
- **A continuation line is indented by eight spaces.**
- **Exactly one blank line between two functions.**

## 2.2 Functions and braces

- **In a definition, the return type stands on its own line and the function name starts the next one**, as GNU asks.
  A declaration stays on one line while it fits.
- **Braces are placed as in Core C**
  ([Functions and braces](../../Progmasoft_Core_C_Coding_Guidelines/Common/FORMATTING.md#22-functions-and-braces)):
  the opening brace of a function, `struct`, `union`, `enum`, `if`, `for`, `while`, `switch` and `do` stands on its own
  line, at the indentation of the statement; GNU's extra indentation of braces is not used.
- **`else` and the `while` of a `do` follow the closing brace**: `} else`, `} else if (`, `} while (`.
- **An empty body is `{ }` on the line after its head.**

## 2.3 Bodies with one statement

As in Core C
([Bodies with one statement](../../Progmasoft_Core_C_Coding_Guidelines/Common/FORMATTING.md#23-bodies-with-one-statement)):
a body of one statement has no braces and stands on the next line; the `if` and the `else` of a statement are judged
separately.

## 2.4 Parentheses and spaces

- **One space between a name and its `(`**, for keywords and for calls alike: `if (`, `while (`, `sizeof (value)`,
  `example_list_free (list)`. A function-like macro is called the same way.
- **`return` takes no parentheses**: `return total;`.
- **One space after each comma**, and a space on each side of binary operators; a unary operator sticks to its operand.
- **A cast is `(type) expression`**, with one space.
- **No space inside square brackets**: `values[i]`.
- **The `*` of a pointer sticks to the name**: `int *values`, `const char *name`.

## 2.5 Breaking long lines

- **Arguments and parameters that do not fit are packed onto the following lines**, aligned after the `(`.
- **A binary operator that continues an expression starts the new line**, as GNU asks: `&&`, `||`, `+`, `==` and the
  others.

```c
bool is_within_limits = list->count + additional <= EXAMPLE_LIST_MAX_VALUES
        && list->capacity <= SIZE_MAX / sizeof (*list->values);
```

## The profile

Copy this file to `.clang-format` at the root of the project. It needs `clang-format` 23; pin one exact version in CI.

```yaml
---
Language: Cpp
BasedOnStyle: GNU

IndentWidth: 8
ContinuationIndentWidth: 8
TabWidth: 8
UseTab: Never
ColumnLimit: 100

BreakAfterReturnType: AllDefinitions
BreakBeforeBraces: Custom
BraceWrapping:
  AfterFunction: true
  AfterStruct: true
  AfterUnion: true
  AfterEnum: true
  AfterCaseLabel: true
  AfterControlStatement: Always
  BeforeElse: false
  BeforeWhile: false
  AfterExternBlock: false
  IndentBraces: false
  SplitEmptyFunction: false
  SplitEmptyRecord: false

AllowShortFunctionsOnASingleLine: Empty
AllowShortBlocksOnASingleLine: Empty
AllowShortIfStatementsOnASingleLine: Never
AllowShortLoopsOnASingleLine: false
AllowShortCaseLabelsOnASingleLine: false
SpaceInEmptyBraces: Always

SpaceBeforeParens: Always
SpacesInParens: Never
SpacesInSquareBrackets: false
SpaceAfterCStyleCast: true
PointerAlignment: Right
DerivePointerAlignment: false
BreakBeforeBinaryOperators: All
AlignOperands: DontAlign
AlignAfterOpenBracket: true

IndentCaseLabels: false
IndentGotoLabels: NoIndent
IndentPPDirectives: AfterHash
PPIndentWidth: 4

SortIncludes:
  Enabled: true
  IgnoreCase: false
IncludeBlocks: Regroup
IncludeIsMainRegex: '$^'
IncludeCategories:
  - Regex: '^<(assert|complex|ctype|errno|fenv|float|inttypes|iso646|limits|locale|math|setjmp|signal|stdalign|stdarg|stdatomic|stdbool|stddef|stdint|stdio|stdlib|stdnoreturn|string|tgmath|threads|time|uchar|wchar|wctype)\.h>$'
    Priority: 1
  - Regex: '^<'
    Priority: 2
  - Regex: '^"'
    Priority: 3

MaxEmptyLinesToKeep: 1
KeepEmptyLines:
  AtStartOfBlock: false
  AtStartOfFile: false
  AtEndOfFile: false
ReflowComments: false
...
```

- `BasedOnStyle: GNU` keeps GNU's spaces before `(`, the return type on its own line in definitions and the binary
  operators at the start of a continuation line. The lines after it change what these guidelines change.
- `IncludeIsMainRegex: '$^'` stops the formatter from moving a source file's own header to the top: the include groups
  of Core C decide the order
  ([Includes](../../Progmasoft_Core_C_Coding_Guidelines/Common/FILES-AND-HEADERS.md#43-includes)).

## What the tool leaves to you

These are checked in review, and the formatter's output is corrected where it differs:

- **One statement per body without braces** (2.3): the formatter keeps the braces it finds.
- **An empty `do` body** is split by the formatter into `{` and `} while (condition);`.
- The order of declaration groups and their blank lines, and the columns of `@param` lines.

A part of a file the formatter must not touch may be wrapped in `/* clang-format off */` and `/* clang-format on */`,
as narrowly as the rule needs.
