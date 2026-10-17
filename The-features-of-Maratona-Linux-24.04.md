# The Features of Maratona Linux 24.04

The Maratona Linux 24.04 is based in the Ubuntu 24.04 LTS, code-named Noble Numbat.


Mozilla Firefox has returned as the default browser installed using the official PPA. GNOME Web, also known as Epiphany, has been kept as a backup. In previous versions, Epiphany had replaced Firefox due to the the Snap format introduced in Ubuntu 22.04.

The default screen reader is [Orca](https://help.gnome.org/users/orca/stable/index.html.en), embedded in the GNOME 44 desktop environment. The reader is disabled by default, and it may be enabled at any moment with the command `orca`.

## Native development tools

The compilers, interpreters, static analysers and native debuggers are available in Ubuntu 24.04's repositories.

### IDEs and text editors

- vim 9.1
- geany 2.0
	- geany-plugins
	- geany-plugin-addons
- emacs 29.3
- gedit 46.2
	- gedit-plugins
- codeblocks 20.03
	- codeblocks-contrib

### C and C++

- gcc 13.2
	- gcc-doc
- gdb 15.0
- valgrind 3.22
- manpages-dev 6.7

### Python 3

- python3 3.12.3
- pyflakes3 3.2.0
- python3-setuptools 68.1.2
- python-is-python3 3.11.4
- pylint 3.0.3
- python3-doc 3.12.3
- pypy3 7.3.15

### Java

- openjdk-21-jdk 21.0.8
- openjdk-21-doc 21.0.8

## Programs unavailable in Ubuntu 24.04's repositories

### Cppreference

- maratona-cppreference-doc
  - cppreference HTML 20250902

### Kotlin

- kotlin 2.3.20
- PDF documentation concerning the Kotlin language in the 2.3.20 version

### IDEs

- Visual Studio Code 1.120.0
- Pycharm Community 2026.1.1
- IntelliJ IDEA Community 2026.1.1
- Clion 2026.1.1

### Visual Studio Code's extensions

- formulahendry.code-runner 0.12.2
- ms-python.python 2026.4.0
- vscode-cpptools 1.32.2
- redhat.java 1.55.2026051309 (linux-x64)
- vscjava.vscode-java-debug 0.59.0
- vscjava.vscode-java-dependency-0.27.2
- fwcd.kotlin 0.2.36
- vscodevim.vim 1.32.4


## Programming documentation

The following packages are available:

- manpages-dev (Linux syscalls and basic functions)
- gcc-doc (documentation for the GNU compilers, gcc, gobjc, g++)
- openjdk-21-doc (Java API documentation)
- python3-doc (Python3 documentation)
- maratona-cppreference-doc-en-html (documentation and examples for C and C++ APIs)
- maratona-kotlin-doc (Kotlin documentation)