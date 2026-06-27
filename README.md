# KAI-Tubes-IF2224-2026

## General Description
This project is an implementation of a **compiler for the Arion programming language**, developed as the final assignment for IF2224 Theory of Formal Languages and Automata. Arion is a Pascal-based programming language built as a case study to understand the full compilation pipeline, from lexical analysis through to program execution.

The compiler is built incrementally across four milestones:

- **Milestone 1 — Lexical Analysis:** Transforms Arion source code into a sequence of tokens using a Finite Automata-based Lexer. Recognized tokens include keywords, identifiers, literals (integer, real, char, string), operators, and delimiters.
- **Milestone 2 — Syntax Analysis:** Constructs a Concrete Syntax Tree (Parse Tree) from the token stream using a Recursive Descent Parser that strictly follows the Arion grammar. Each grammar production rule is mapped to a recursive function in the parser.
- **Milestone 3 — Semantic Analysis:** Converts the Parse Tree into an Abstract Syntax Tree (AST), then performs semantic analysis including declaration checking, type checking, scope resolution, assignment validation, procedure/function call verification, array and record access, and produces a symbol table (`tab`, `btab`, `atab`) along with an annotated Decorated AST.
- **Milestone 4 — Code Generation & Interpretation:** Generates P-machine instruction-based intermediate code from the Decorated AST, then executes it using a stack-based interpreter. The final output is the actual execution result of the Arion program.

The main executable is `arion_parser`. It runs the entire pipeline automatically: it accepts Arion source code, a token stream, or a parse tree as input, and produces the full output from Milestone 1 through Milestone 4.

## Features
- Lexer for Arion source code (Milestone 1).
- Token stream reader for Milestone 1 output.
- Recursive Descent Parser for the Arion grammar (Milestone 2).
- Parse tree reader for Milestone 2 output.
- Parse tree to AST conversion via Syntax-Directed Translation (Milestone 3).
- Semantic analysis: declaration checking, scope resolution, type checking, assignment validation, procedure/function call verification, control-flow condition checking, array access, record field access, and function result validation.
- Symbol tables `tab`, `btab`, and `atab`.
- Decorated AST annotated with type, lexical level, block index, and symbol table index.
- **Code generation** to P-machine intermediate code (instructions: LIT, LOD, STO, ALOD, ASTO, CAL, INT, JMP, JPC, OPR, RET) (Milestone 4).
- **Stack-based interpreter** that executes intermediate code with full support for control flow (if, while, repeat, for, case), procedure/function calls, array access, arithmetic/logical operations, and built-in I/O (`writeln`, `readln`) (Milestone 4).
- Runtime error detection: division by zero, modulo by zero, integer overflow, stack overflow, array out-of-bounds, and invalid memory access.
- Error handling for lexical errors, syntax errors, semantic errors, intermediate code errors, and runtime errors.
- Output can be displayed to the terminal and/or saved to a file.

## Requirements
- Windows/Linux/macOS.
- C++ compiler with C++17 support; `g++` is recommended.
- `make` for building via Makefile.
- A shell/terminal to run commands.

## Build and Clean
Build the main program:

```bash
make
```

Rebuild from scratch:

```bash
make -B
```

Clean build artifacts:

```bash
make clean
```

Notes:
- The Makefile already uses `-std=c++17`.
- If `make` is not available on Windows, run from MSYS2/MinGW/Git Bash, or use `mingw32-make` depending on your environment.

## Running Milestone 1
Milestone 1 is the lexical analysis phase. If the standalone `lexer` executable is available, run:

```bash
./lexer test/milestone-1/input-1.txt
```

To save the token stream to a file:

```bash
./lexer test/milestone-1/input-1.txt output-m1.txt
```

On Windows:

```bash
.\lexer.exe test\milestone-1\input-1.txt output-m1.txt
```

The lexer output is a token stream, for example:

```txt
programsy
ident (Hello)
semicolon
varsy
ident (a)
```

As of Milestone 4, the lexer is also used automatically by `arion_parser` when the given input is Arion source code.

## Running Milestone 2
Milestone 2 is the syntax analysis phase. In the latest version, the parse tree is still printed under the `=== Parse Tree ===` section of the main program output.

Run from Arion source code:

```bash
make run INPUT=test/milestone-2/input-1.txt
```

Run from a Milestone 1 token stream:

```bash
make run INPUT=test/milestone-1/output-1.txt
```

Save output to a file:

```bash
make run-output INPUT=test/milestone-2/input-1.txt OUTPUT=output-m2.txt
```

The latest program output includes not just the parse tree, but also the symbol table, decorated AST, intermediate code, and interpreter output, since the pipeline now extends through Milestone 4.

## Running Milestone 3
Milestone 3 is the semantic analysis phase. The program accepts source code, a token stream, or a parse tree as input.

Run from Arion source code:

```bash
make run INPUT=test/milestone-3/input-1.txt
```

Run from a Milestone 2 parse tree:

```bash
make run INPUT=test/milestone-2/output-1.txt
```

Save output to a file:

```bash
make run-output INPUT=test/milestone-3/input-1.txt OUTPUT=output-m3.txt
```

Milestone 3 output contains the following sections:

```txt
=== tab ===
=== btab ===
=== atab ===
=== Parse Tree ===
=== Decorated AST ===
```

If a semantic error is found, the program returns exit code `1` and displays an error list, for example:

```txt
=== Semantic Errors ===
- Undefined identifier: x
```

## Running Milestone 4
Milestone 4 is the code generation and interpretation phase. The program generates intermediate code from the Decorated AST and executes it using a stack-based interpreter. Milestone 4 runs automatically after the Milestone 3 pipeline succeeds.

Run from Arion source code:

```bash
make run INPUT=test/milestone-4/for_simple.txt
```

Save output to a file:

```bash
make run-output INPUT=test/milestone-4/for_simple.txt OUTPUT=output-m4.txt
```

On Windows:

```bash
.\arion_parser.exe test\milestone-4\for_simple.txt output-m4.txt
```

The full Milestone 4 output contains the following sections:

```txt
=== tab ===
=== btab ===
=== atab ===
=== Parse Tree ===
=== Decorated AST ===
=== Intermediate Code ===
=== Interpreter Output ===
```

If a runtime error occurs, an additional section will appear:

```txt
=== Interpreter Errors ===
- Interpreter: division by zero
```

### Milestone 4 Output Example

Source code (`test/milestone-4/for_simple.txt`):

```pascal
program ForTest;
var i: integer;
begin
  for i := 1 to 3 do
  begin
    writeln(i);
  end;
end.
```

Output (Intermediate Code and Interpreter sections):

```txt
=== Intermediate Code ===
0 INT 0 4
1 JMP 0 2
2 LIT 0 1
3 STO 0 3
4 LOD 0 3
5 LIT 0 3
6 OPR 0 12
7 JPC 0 15
8 LOD 0 3
9 OPR 0 14
10 LOD 0 3
11 LIT 0 1
12 OPR 0 2
13 STO 0 3
14 JMP 0 4
15 RET 0 0

=== Interpreter Output ===
1
2
3
```

### Runtime Error Detection

Milestone 4 detects various runtime errors. Example using `div_by_zero.txt`:

```pascal
program DivByZero;
begin
  writeln(1 div 0);
end.
```

Output:

```txt
=== Interpreter Output ===

=== Interpreter Errors ===
- Interpreter: division by zero
```

Detected runtime errors include:
- **Division by zero** — division or modulo operation with zero.
- **Integer overflow** — integer operation result exceeds the representable range.
- **Stack overflow** — recursion depth exceeds the stack limit (10,000 slots).
- **Array out-of-bounds** — array element access outside the declared index range.
- **Invalid memory access** — LOD/STO/ALOD/ASTO operation on an invalid address.

## Input File Format (`.txt`)
The `arion_parser` executable accepts three forms of input:

1. Plain Arion source code.
2. A token stream produced by Milestone 1.
3. A parse tree produced by Milestone 2.

Example source code:

```txt
program Hello;

var
  a, b: integer;

begin
  a := 5;
  b := a + 10;
  writeln('Result = ', b);
end.
```

Example token stream:

```txt
programsy
ident (Hello)
semicolon
varsy
ident (a)
comma
ident (b)
colon
ident (integer)
semicolon
```

Example parse tree:

```txt
<program>
├── <program-header>
│   ├── programsy
│   ├── ident(Hello)
│   └── semicolon
```

## Project Directory Structure
```text
Arion-Language-Compiler/
├── Makefile
├── README.md
├── doc/
│   ├── laporan-milestone-1/
│   ├── laporan-milestone-2/
│   ├── laporan-milestone-3/
│   └── laporan-milestone-4/
├── src/
│   ├── main.cpp
│   ├── lexer/
│   │   ├── lexer.h
│   │   ├── lexer.cpp
│   │   ├── token.h
│   │   ├── token.cpp
│   │   ├── token_stream_reader.h
│   │   └── token_stream_reader.cpp
│   ├── parser/
│   │   ├── parser.h
│   │   ├── parser.cpp
│   │   ├── parse_tree_node.h
│   │   ├── parse_tree_node.cpp
│   │   ├── parse_tree_reader.h
│   │   ├── parse_tree_reader.cpp
│   │   ├── parse_tree_utils.h
│   │   └── parse_tree_utils.cpp
│   ├── semantic/
│   │   ├── ast_builder.h
│   │   ├── ast_builder.cpp
│   │   ├── ast_formatter.h
│   │   ├── ast_formatter.cpp
│   │   ├── ast_node.h
│   │   ├── ast_node.cpp
│   │   ├── semantic_analyzer.h
│   │   ├── semantic_analyzer.cpp
│   │   ├── symbol_table.h
│   │   └── symbol_table.cpp
│   ├── codegen/
│   │   ├── intermediate_code.h
│   │   └── intermediate_code.cpp
│   └── interpreter/
│       ├── interpreter.h
│       ├── interpreter.cpp
│       ├── runtime_value.h
│       └── runtime_value.cpp
└── test/
    ├── milestone-1/
    ├── milestone-2/
    ├── milestone-3/
    └── milestone-4/
```

## Authors
Team **Kai**:
- Jonathan Kris Wicaksono (13524023)
- Vincent Rionarlie (13524031)
- Muhammad Aufar Rizqi Kusuma (13524061)
- Bryan Pratama Putra Hendra (13524067)
