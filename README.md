# 🧱 Dust Language Compiler

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![ANTLR4](https://img.shields.io/badge/ANTLR-4.11.1-red?style=for-the-badge)

> **Course:** Compiler Design
> **Status:** Complete (Front-end Semantic Analysis)

A compiler front-end for **Dust**, a custom object-oriented programming language. This project implements the lexical analysis, parsing, and semantic analysis phases, culminating in the generation of a hierarchical symbol table and error reporting.

## 🔍 Overview

The compiler reads source code written in **Dust**, parses it into a tree structure using ANTLR4, and traverses the tree to validate semantic rules.

**Key capabilities:**
* **Grammar Definition:** Uses `Dust.g4` to define tokens and syntax rules (classes, methods, control flow, arrays).
* **Symbol Table Construction:** Builds a scope hierarchy (Global $\rightarrow$ Class $\rightarrow$ Method $\rightarrow$ Block).
* **Semantic Analysis:**
    * Detects duplicate declarations (classes, methods, variables).
    * Validates variable and type existence.
    * Checks for circular inheritance (if applicable) and type mismatches.

## 🛠 Project Structure

```text
Compiler/
├── grammar/          # ANTLR4 grammar definition (Dust.g4)
├── gen/              # Auto-generated Lexer, Parser, and Visitors
├── src/              # Core compiler logic
│   ├── Compiler.java          # Entry point (Main)
│   ├── ProgramPrinter.java    # Phase 3/4: Main Semantic Analyzer (Listener)
│   ├── SymbolTable.java       # Hierarchical Symbol Table implementation
│   └── Utils.java             # Error reporting helpers
├── sample/           # Test input files (Dust source code)
└── lib/              # ANTLR runtime JARs