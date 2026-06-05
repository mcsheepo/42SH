# 42sh - The Next-Generation Command Line Interpreter

A robust, POSIX-compliant shell built from scratch in C. 

42sh was designed to solve the rigidity of legacy shells by introducing a **Modular LL Parser** and an **Abstract Syntax Tree (AST)** engine. Instead of treating commands as raw strings, 42sh understands the logical structure of your input before execution, ensuring zero-latency processing, infinite pipeline stability, and easy extensibility.

---

## 🚀 Key Features

* **AST-Driven Engine:** Commands are parsed into an Abstract Syntax Tree, guaranteeing priority rules (like `;`, `|`, `&&`) are strictly followed without crashing the interpreter.
* **Modular Architecture:** New features can be "plugged" into the parser without modifying the core engine, preventing regression bugs.
* **Smart Globbing:** Dynamic expansion of wildcards (`*`, `?`, etc.) allowing intuitive file manipulation.
* **State & Environment Awareness:** Full integration of local variables, environment variables (`$USER`, `$HOME`), and the elusive return status variable (`$?`).
* **Advanced Redirections & Piping:** Flawless handling of `|`, `<`, `>`, `<<`, and `>>`, capable of sustaining massive stress tests.
* **Custom Built-ins:** Optimized versions of core commands including `cd`, `env`, `setenv`, `unsetenv`, `exit`, `which`, and `where`.

---

## 🛠️ Architecture

Unlike monolithic shells, 42sh processes input through a strict pipeline:
1. **Lexer:** Tokenizes the raw input string into manageable, semantic chunks.
2. **LL Parser:** Validates grammar and builds the AST from the tokens.
3. **Expander:** Replaces variables and handles globbing dynamically on the AST leaves.
4. **Executor:** Recursively walks the AST, executing branches safely using `fork`, `pipe`, and `execve`.

---

## 📦 Installation & Usage

### Prerequisites
* GCC or Clang
* Make
* Criterion (for unit testing)

### Compilation
Clone the repository and compile the project using the provided Makefile:
```bash
git clone git@github.com:username/42sh.git
cd 42sh
make
