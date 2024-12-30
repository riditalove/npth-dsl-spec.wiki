# Get the ANTLR book here [ANTLR](https://drive.google.com/file/d/1LZOAIUIJTT1ePKAl-Ja5C7r1X2teUpqW/view?usp=sharing)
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

## ANTLR's visitor pattern

ANTLR's visitor mechanism simplifies the process of navigating and processing parse trees by associating specific context nodes with their corresponding visitor methods.
Key Points About the visit() Method
Generic Return Type:

The visit() method in ParseTreeVisitor has a generic return type <T>. This allows you to define the type of data produced when visiting nodes (e.g., ASTNode, String, Integer, etc.).
Context-Specific Methods:

The visit() method dynamically delegates processing to the appropriate context-specific method based on the parse tree's rule name (as defined in your grammar file).
For example, given grammar rules like program, statements, and statement, ANTLR generates methods visitProgram(ProgramContext ctx), visitStatements(StatementsContext ctx), and visitStatement(StatementContext ctx) in the visitor class.
Custom Visitor Implementation:
You create a subclass of the generated visitor class (e.g., MyVisitor) to define the logic for each node. The behavior of these methods determines how the parse tree is processed.

## Key Observations
**Dynamic Method Dispatch:**
The visit() method in the AbstractParseTreeVisitor automatically invokes the appropriate context-specific method like visitProgram() or visitStatement() based on the parse tree structure.

**Custom Logic in Visitor:**
You can define what happens for each rule in the grammar. For instance, visitStatement() extracts the string value and processes it accordingly.

**ASTNode Integration:**
By using a custom type like ASTNode, you can build an abstract syntax tree (AST) or any intermediate representation during the traversal.
This design makes it straightforward to extend the functionality by simply adding more logic to context-specific methods in the custom visitor (MyVisitor). The abstraction provided by ANTLR reduces boilerplate and ensures type-safe traversal of the parse tree.[Read this to know more about the visitor pattern](https://www.antlr.org/api/Java/org/antlr/v4/runtime/tree/ParseTreeVisitor.html)