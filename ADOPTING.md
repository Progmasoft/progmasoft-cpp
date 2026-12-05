<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Adopting Progmasoft Core C++ Coding Guidelines

A project adopts Progmasoft Core C++ Coding Guidelines by pointing to them, copying their two tool profiles and
writing down, once, where it deviates.

## 1. Point to the guidelines

Add a short section to the project's contributing guide:

```markdown
## C++ style

C++ code follows [Progmasoft Core C++ Coding Guidelines](https://github.com/Progmasoft/progmasoft-cpp).
`clang-format` and `clang-tidy` enforce what they can; review covers the rest.
Deviations of this project are listed below.
```

Do not copy the rules into the project. A copy drifts from the guidelines, and two documents that disagree are worse
than one.

State the language version in the same section, C++20, C++23 or C++17; [the guidelines say how to
choose](Progmasoft_Core_Cpp_Coding_Guidelines/Common/LANGUAGE.md), and the project follows the page of its version
([C++20](Progmasoft_Core_Cpp_Coding_Guidelines/Cpp20/LANGUAGE.md),
[C++23](Progmasoft_Core_Cpp_Coding_Guidelines/Cpp23/LANGUAGE.md), which adds to the C++20 page,
[C++17](Progmasoft_Core_Cpp_Coding_Guidelines/Cpp17/LANGUAGE.md)).

## 2. Copy the profiles

| File | From |
| --- | --- |
| `.clang-format` | [Formatting: the profile](Progmasoft_Core_Cpp_Coding_Guidelines/Common/FORMATTING.md#the-profile) |
| `.clang-tidy` | [Tooling: the clang-tidy profile](Progmasoft_Core_Cpp_Coding_Guidelines/Common/TOOLING.md#132-the-clang-tidy-profile), with the path filters set to the project's directories |
| compiler flags | [Tooling: flags](Progmasoft_Core_Cpp_Coding_Guidelines/Common/TOOLING.md#flags), in the build files of the project |

The profiles are in the public domain (see [LICENSE.md](LICENSE.md)), so they can be copied under the project's own
license. Note the revision of the guidelines they come from in a comment at the top of each file, so a later update can
be compared.

## 3. Record the deviations

Every project has a few rules of its own: a namespace root, an include prefix, a test framework, a component that must
use exceptions because its host does. List them in the contributing guide, each with its reason:

```markdown
### Deviations

- Assertion failures are reported by throwing, as the Catch2 API requires; exceptions stay inside the library
  (Errors, 7.1).
```

Within the project, its documented rule wins over the guidelines. An undocumented difference is not a deviation; it is
code that has not caught up yet.

## 4. Converge gradually

Existing code is not rewritten in one sweep. A file follows the guidelines where it is changed. A purely mechanical
change, such as applying `clang-format` to a directory or renaming a member convention, is its own pull request, never
mixed with a change in behavior, so that review and `git blame` stay useful.

## C projects

A C project adopts [Progmasoft Core C Coding Guidelines](Progmasoft_Core_C_Coding_Guidelines/Common/PRINCIPLES.md) the same way: it points to them in its
contributing guide, copies [the `.clang-format` profile](Progmasoft_Core_C_Coding_Guidelines/Common/FORMATTING.md#the-profile) and [the `.clang-tidy`
profile](Progmasoft_Core_C_Coding_Guidelines/Common/TOOLING.md#111-the-clang-tidy-profile), and records its deviations.
It names its version, C11 or GNU99, in the same guide; without one, it is C11.

## Projects that follow the guidelines

| Project | Deviations recorded in |
| --- | --- |
| [Progmasoft/catch3](https://github.com/Progmasoft/catch3) | the Progmasoft-authored sources under `src/Progmasoft/`; code derived from Catch2 keeps its upstream style |
