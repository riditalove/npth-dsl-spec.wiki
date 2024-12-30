## Work Flow
1. Write the grammar in a .g4 extension file
2. Right click on the grammar file and select "generate ANTLR recognizer"
3. It will generate many files including lexer, parser and visitor class
4. The parser will create a parse tree. 
5. In order to traverse the parse tree, a visitor class is needed. ANTLR already generates a visitor class
6. But to make it more customis


