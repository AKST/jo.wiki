# Compiler Passes

1. Block Lexing
2. Token Lexing
3. Syntax Parsing
4. Canonicalisation
5. ???

## Block Lexing

Since this language has indent sensitive syntax, the first pass figures out where indentations are occuring in the source code. This will emit lines of text as well as indents, dedents, and end of source tokens. The only real error that can occur during this phase (other than implementation flaw), is when inconsistent indentation is detected.

## Token Lexing

Normally the first phases of the compiler, lexing is simplying just generating more significance from the source so the parser can operate on a higher level. This will also pick a variety of smaller syntax errors earlier one n the compiler.

## Syntax Parsing

Here we're building a 1:1 representation of the source code provided to the compiler, this is not a canonical representation that optimisations or codegen will operate on, but more so a syntax level representation which can be desugared into a more canonical representation later on.

## Canonicalisation

This takes the 1:1 syntax pass and builds a more canonical representation of the syntax that is distilled to as few constructs as possible, reducing the number of vectors required to perform optimisations. 