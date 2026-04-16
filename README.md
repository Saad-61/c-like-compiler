# CC Project

An educational compiler pipeline written in Python. The project tokenizes a small C-like language, builds an abstract syntax tree, runs basic semantic checks, generates LLVM IR, applies a few simple optimizations, and emits assembly output.

## Features

- Lexical analysis with PLY
- Parsing into an AST
- Basic semantic checks for declarations, assignments, and function scopes
- LLVM IR generation with `llvmlite`
- Simple IR optimizations such as constant folding, dead-code elimination, and strength reduction
- AST visualization through Graphviz

## Repository Layout

- `main.py` - Orchestrates lexing, parsing, semantic checks, IR generation, optimization, and code emission
- `lexer.py` - Token definitions and lexer rules
- `parser.py` - Grammar rules and AST node definitions
- `semantic.py` - Symbol table and semantic validation
- `ir_generator.py` - LLVM IR generation
- `assembly_generator.py` - Experimental IR-to-assembly backend helpers
- `test_code.txt` - Sample source program used by the pipeline

## Requirements

- Python 3.10+ recommended
- `ply`
- `llvmlite`
- `graphviz` Python package
- Graphviz system binaries installed and available on PATH

Install the Python dependencies with:

```bash
pip install ply llvmlite graphviz
```

## Run

The main entry point reads `test_code.txt` and runs the full compiler pipeline:

```bash
python main.py
```

## Generated Files

Running the project can generate files such as:

- `output.ll`
- `optimized_output.ll`
- `output.s`
- `optimized_output.s`
- `ast.pdf`
- `parser.out`
- `parsetab.py`

These are treated as build artifacts and should not be committed.

## Example Input

The sample program in `test_code.txt` demonstrates:

- function declaration and calls
- variable declarations and assignments
- arithmetic expressions
- an `if` statement

## Notes

This project is a compiler prototype. The front end and semantic analysis are intentionally small and are best suited for experimentation and coursework rather than production use.
