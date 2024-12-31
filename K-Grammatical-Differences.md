## Parent-Child Linear Relationship
```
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
```
### The parse tree generated for this code
 `MyRect1 : create Rectangle red ( MyCircle1 : create Circle blue) MyCircle2 : create Circle pink`
![parseTree](https://github.com/user-attachments/assets/b7e4c990-6097-42ed-aef0-49741178bf19)


## Parent-child-sibling relationship
```
grammar DSL3; // The name of the grammar is DSL

// Lexer rules
COLON       : ':';                          // Colon separator
NAME        : [A-Z][a-z]*[A-Z][a-z]*[0-9]*; // Matches object names like MyRect1, MyCircle2
ACTION      : 'create';                     // Matches the 'create' action keyword
SHAPE       : 'Rectangle' | 'Circle';       // Matches shapes
LPAREN      : '(';
RPAREN      : ')';
COLOR       : 'red' | 'blue' | 'green' | 'yellow' | 'pink' | 'white'; // Restrict to specific colors
ARROW       : '->';
WS          : [ \t\r\n]+ -> skip;           // Skip spaces, tabs, and newlines

// Parser rules
program     : statements?;                  // The program consists of zero or more statements
statements  : (relation | statement)+;      // One or more relations or statements
statement   : NAME COLON ACTION SHAPE COLOR?
              (ARROW LPAREN statements RPAREN)?; // Optional nested statements
relation    : (NAME ARROW NAME)+;             // One or more NAME ARROW NAME sequences
```

### The parse tree generated for the code
```
MyRect1 : create Rectangle blue
MyCir1 : create Circle red
MyRect1 -> MyCir1
```
![parseTree](https://github.com/user-attachments/assets/99e6b7bb-4870-4b2f-95b6-2bb2b329bb85)

