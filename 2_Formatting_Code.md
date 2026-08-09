# 1. Formatting Code

:memo: The most widely used tool for formatting C++ code is [clang-format](https://clang.llvm.org/docs/ClangFormat.html) - mainly because it integrates well into modern IDE's and Continuous Integration / Continuous Development (CI/CD) pipelines. `clang-format` is used to enforce a consistent coding style among a development team or throughout a specific project. 

:memo: Two other formatting tools you can use are:

1. [Artistic Style (AStyle)](https://astyle.sourceforge.net/): A highly customisable source code indenter, formatter, and beautifier for the C, C++, C++/CLI, Objective-C, C# and Java programming languages. 
2. [Uncrustify](https://github.com/uncrustify/uncrustify): An open-source code beautifier for C, C++, C#, Objective-C, D, Java, Pawn and Vala. It is also highly configurable.

:memo: For the remainder of this tutorial we will focus on the `clang-format` formatting tool.

# 1.1 `clang-format`

:memo: `clang-format` was developed by the [LLVM project](https://github.com/llvm/llvm-project). **LLVM** is an **open-source, modular collection of compiler and toolchain technologies**. 

:memo: `clang-format` **is an automated tool used to format C++ code based on a customizable configuration file**. It *eliminates manual indentation arguments among team members* by enforcing a consistent style automatically.

:memo: To use `clang-format` you have to install it on your system. However, always first check if you already have it on your system by typing `clang-format --version` in your terminal. If you don't have it, we can now install `clang-format` using the package manager for your operating system or install it via Python's package manager (`pip`) for a platform-independent solution.

* **Cross-Platform (Quickest)** - If you have Python installed, you can quickly get an isolated binary without compiling anything using [PyPI clang-format](https://pypi.org/project/clang-format/):

    ```bash
    pip install clang-format
    ```

* **Linux** - Most distributions bundle `clang-format` in their official repositories.

  * **Ubuntu / Debian**:

    ```bash
    sudo apt update
    sudo apt install clang-format
    ```

    * To install a specific version, use `sudo apt install clang-format-17` or check [LLVM Debian/Ubuntu packages](https://apt.llvm.org/) for instructions.)

  * **Fedora / RHEL / Rocky Linux**:

    ```bash
    sudo dnf install clang-tools-extra
    ```

    * On older Fedora versions, use `sudo dnf install clang`.

  * **Arch Linux**:

    ```bash
    sudo pacman -S clang
    ```

* **macOS** - The easiest method is using the [Homebrew Formulae for clang-format](https://formulae.brew.sh/formula/clang-format):

  ```bash
  brew install clang-format
  ```

    * Alternatively, if you already have the full LLVM toolchain installed via Homebrew, you can find the python script wrapper located at `/usr/local/opt/llvm/share/clang/clang-format.py`. 

* **Windows (Option 1): Standalone Installer**

   1. Go to the [LLVM GitHub Download Page](https://github.com/llvm/llvm-project/releases/).
   2. Select the most stable LLVM version (the second or third from the latest one). 
   3. As you scroll down the page you will find a lot of binaries under the headline **Assets**. For a 64-bit windows system download the correct binary e.g., `LLVM-22.1.8-win64.exe` for `LLVM 22.1.8`.
   5. Run the installer and ensure you check **"Add LLVM to the system PATH"** during installation. This will install `clang-format` among other libraries. 

* **Windows (Option 2): Visual Studio** - If you use Visual Studio, open the **Visual Studio Installer**, navigate to **"Desktop development with C++"**, and check the optional component **"C++ Clang tools for Windows"**.


:memo: Once installed, verify you have `clang-format` by checking the version in your terminal or command prompt: 

```bash
clang-format --version
```

:memo: Documentation for `clang-format` can be found [here](https://clang.llvm.org/docs/ClangFormat.html). 


