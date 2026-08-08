# Creating professional C++ projects

:memo: To create a professional C++ project that other developers can easily follow, you need:

1. **Clear seperation of tasks** - seperate code into relevant sub-folders.
2. **Strict code quality enforcement** - crucial for harmony if working in a team.
3. **Automated package management** - for managing third-party libraries your project is dependent on.

:memo: To help achieve the above, this repo will introduce you to the following:

* How to structure your project
* How to use the automated tool `clang-format` to format your C++ code the same way throughout your project.
* How to use the C++ linter and static analysis tool, `clang-tidy` to find programming errors, bug-prone patterns, and style violations.
* How to manage third-party libraries using `vcpkg`.

:memo: To round out your professional environment, we will also look at how you can incorporate the following automated tools if committing your project to GitHub:

* **.gitignore** - Tell Git which files and folders should not be committed to GitHub.
* **Linter Runner**: Use [pre-commit](https://pre-commit.com/) hooks to block unformatted code from entering your git history.
* **CI/CD Automation**: Implement [GitHub Actions](https://github.com/features/actions) using the `lucasg/setup-cmake` and `run-vcpkg` tasks to format, check, build, and test your program on every push.
* **Sanitizers**: Append `-fsanitize=address,undefined` flag parameters to your debug build configurations to catch runtime memory corruption instantly. 

## Assumptions

:memo: In this repo, I assume you have a solid or some understanding of C++ 17 and CMake. If not, check out my [Introduction to CMake]() repo. CMake is crucial for writing cross-platform projects.