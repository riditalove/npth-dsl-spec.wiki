## Work Flow
1. Write the grammar in a .g4 extension file
2. Right click on the grammar file and select "generate ANTLR recognizer"
3. It will generate many files including lexer, parser and visitor class
4. The parser will create a parse tree. 
5. In order to traverse the parse tree, a visitor class is needed. ANTLR already generates a visitor class (Interface)
6. This visitor class extends AbstractParseTreeVisitor class ( which is in [org.antlr.v4.runtime.tree](https://www.antlr.org/api/Java/org/antlr/v4/runtime/tree/package-summary.html) package)
7. The visitor Interface has all the necessary methods declared which will be overridden by the custom visitor class made by the programmer. 
8. Here is MyVisitor class comes into picture.
9. MyVisitor has 2 methods in order to traverse the parse tree. visitProgram() and visitStatements(). Both of the method will return a ASTNode type object.
10. ASTNode class is also custom made.
11. After converting the default parse tree into ASTNode ( made by us ), it will contain only the necessary details. ( For example : shape,color, nested child etc)
12. The ASTNode will be converted into JSON file and The JSON will be converted to svg
13. In this current version, a parent can only have one child. So, a linked list has been used. In future, there will be sibling relationship between two nodes. In this case,Linked list may fail. So, the idea could be every node should have two more properties. selfId and parentId. The selfId will have the node's id and parentId will have the id of its parent.and we can get the parentId by getElementbyId() method.


