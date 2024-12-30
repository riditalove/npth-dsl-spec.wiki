## Why do we need ANTLR
1. It generates parsers in multiple languages (e.g., Java, C#, Python, JavaScript, Go), offering flexibility for developers using different ecosystems.<br><br>
2. **Abstract Syntax Tree (AST) Construction**<br>
After ANTLR generates a parse tree, your custom visitor (like MyVisitor) traverses this tree and constructs an Abstract Syntax Tree (AST). The AST is a simplified and more meaningful representation of the program's logic.<br>
For instance:<br>
ANTLR’s parse tree contains every detail about grammar rules.
On the other hand, the AST focuses only on meaningful nodes like Rectangle, Circle, Color, etc.
This AST is critical because it serves as the input for subsequent steps, such as creating a linked list or generating graphical outputs.<br><br>
3. **DSL Execution**: <br>
The AST built using ANTLR and your custom visitor bridges the gap between your DSL and its execution:
Your DSL grammar defines how users can write programs (syntax and structure).
ANTLR ensures this grammar is followed by parsing the input correctly.
Once parsed, the AST is used to execute the DSL instructions, creating the desired graphics.
ANTLR essentially enables your DSL to come alive, allowing developers to describe complex graphical scenes in a simple textual format.<br><br>
4. **Avoiding Reinventing the Wheel**<br>
Without ANTLR, you’d have to:
  * Write a custom tokenizer to break the DSL into meaningful chunks.
  * Build a grammar parser to verify the structure of the DSL.
  * Create error-handling mechanisms for invalid DSL input.<br><br>
ANTLR automates all this:
  * You define your DSL grammar in a structured format (ANTLR .g4 file).
  * ANTLR generates the parser, lexer, and visitor code.
  * It also provides robust error handling for free.
This significantly reduces the effort, making ANTLR an invaluable tool for DSL development.
5. **Future-Proofing Your DSL** <br>
ANTLR offers flexibility:

* **Extending Grammar**: If you add new features (e.g., animations or grouping of shapes), you only need to update the grammar file, and ANTLR handles the rest.
* **Cross-Language Support**: ANTLR-generated parsers can work in multiple languages (Java, Python, C#, etc.), making your DSL portable.

## Lexer , Parser

ANTLR generates lexer , parser. Lexer breaks input text into tokens (small meaningful units like keywords, identifiers, or symbols). and
Parser analyzes tokens to ensure they follow the language's grammar and builds a syntax tree.

## Purpose of AST

AST (Abstract Syntax Tree) is a simplified and more meaningful representation of the program's logic.
For instance:
* ANTLR’s parse tree contains every detail about grammar rules.
* Your AST focuses only on meaningful nodes like Rectangle, Circle, Color, etc.
* Parse Tree can be varied according to any change in grammar. But minor change is occurred in AST. Because, AST only deals with the main properties of the grammar. ( For example: color,shape, action etc). It remains almost the same regardless of the grammatical syntax. So, No matter how you change the syntax of the DSL, the parse tree might change, but AST will be remain almost the similar.

## Custom Visitor (MyVisitor class)

ANTLR already generates a visitor class. A visitor class visit each of the node of the tree. ANTLR already provides a visit() method in its public AbstractParseTreeVisitor(). Go through the documentation [know more about visit() method](https://www.antlr.org/api/Java/org/antlr/v4/runtime/tree/ParseTreeVisitor.html)
if we wrap up the whole concept then we can conclude that, visit() method takes a parseTree and it's return type is generic type <T>. Here the generic type that we defined is ASTNode. You can also use your own generic type. or use ASTNode type. Now, when the parse tree is passed as a parameter in the visit() method, it will check according to the RuleName. Meaning, If you see the Rules in the grammar.g4 file, you will see the rules "program" and "statements", "statement". Now , the visit() method will decide which context the parse tree should be passed. If the context is program, then it will call its visitProgram() method. If the context is statement, then it will call its visitStatement() method. Now, these how these method will be executed will be programmed by the programmer in MyVisitor class