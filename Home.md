# DSL Grammar Documentation - Primary version

## Key Features
1. Shapes : Rectangle, Circle
2. Color
3. Linear Parent-Child relation ( No Sibling )

## Table of Contents
1. [Introduction](#introduction)
2. [Requirements](#requirements)
3. [Grammar Design](#grammar-design)
4. [Implementation](#implementation)
5. [Challenges and Solutions](#challenges-and-solutions)
6. [Results](#results)
7. [Future Work](#future-work)
   
---

## Introduction
### Purpose
The Domain-Specific Language (DSL) is designed to generate business flowcharts effectively. It eliminates the need for mundane drag-and-drop operations—simply write the code, and the DSL will render the flowchart based on the input.

---

## Requirements
1. Tool : ANTLR
2. JAR file : antlr-4.13.2-complete.jar
3. JDK : anything above JAVA 11
4. IDE : IntelliJ IDE

---

## Steps to Generate Files with ANTLR:
To develop the DSL from scratch, **ANTLR** is utilized to generate the lexer and parser. The **IntelliJ IDE**, equipped with the ANTLR plugin, aids in visualizing the parse tree and streamlining the workflow.



1. **Create a `.g4` file**  
   - This file contains the grammar definitions.

2. **Configure ANTLR**  
   - Right-click on the `.g4` file.  
   - Select **Configure ANTLR**.  
   - Specify the folder where ANTLR will generate the output files.

3. **Generate ANTLR Recognizer**  
   - Right-click on the `.g4` file again.  
   - Select **Generate ANTLR Recognizer**.

### Generated Files
The following files are created by this process:
- **Lexer**
- **Parser**
- **Listener**
- **Visitor**
- **BaseListener**
- **BaseVisitor**


## Grammar Design
### Core Concepts
- **Keywords**: `create`
- **Operators**: `:`
- **Syntax**: `ObjectName : action Shape color` 
- **Syntax for Nested Statement** : `ObjectName1 : action Shape color ( ObjectName2 : action Shape color )`
_here ObjectName2 is the child node of ObjectName1_

### Example Grammar Rules
```antlr
grammar DSL2;// The name of the grammar is DSL
// This WS rule (WhiteSpace) skip spac
// Lexer rules

COLON       : ':';                        // Colon separator
NAME        : [A-Z][a-z]*[A-Z][a-z]*[0-9]*;             // Matches object names like MyRect, MyCircle
ACTION      : 'create' ;                // Matches the 'create' action keyword
SHAPE       : 'Rectangle' | 'Circle';  // Matches shapes
LPAREN      : '(';
RPAREN      : ')';
COLOR       : [a-z]+;
WS          : [ \t\r\n]+ -> skip;  // Skip spaces, tabs, and newlines

// Parser rules

program     : statements  ;                // The program consists of zero or more statements
statements : statement*;
statement   : NAME COLON ACTION SHAPE COLOR? ( LPAREN statements RPAREN )? ;

