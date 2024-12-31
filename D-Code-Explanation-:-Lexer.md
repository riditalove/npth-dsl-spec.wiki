# Introduction to Lexer

## Definition
The Lexer is responsible for breaking down an input stream (text code) into tokens. These tokens can then be processed further by a Parser to understand the structure of the code.

## How it Works
The Lexer reads input text and matches it against predefined patterns (rules). Each time it identifies a valid pattern, it creates a token. These tokens represent meaningful pieces of the code, such as keywords, operators, and identifiers.
For example, if the input text is:
`create MyRect : Rectangle` 
> The Lexer would generate tokens such as ACTION (create), NAME (MyRect), COLON (:), and SHAPE (Rectangle) based on the grammar rules defined in the .g4 file. In summary, this Lexer is part of the toolchain that reads and breaks down the code written in the DSL into smaller, understandable units (tokens) that can later be parsed and processed to generate the graphical flowchart

## Tokens
`public static final int COLON=1, NAME=2, ACTION=3, SHAPE=4, LPAREN=5, RPAREN=6, COLOR=7, WS=8;` <br>
These are constants representing different types of tokens. Each token type is assigned an integer value (e.g., COLON = 1, NAME = 2).
These tokens correspond to elements in the grammar like : (COLON), variable names (NAME), actions (ACTION), and shapes (SHAPE).

## Channel Names:
`public static String[] channelNames = {
   "DEFAULT_TOKEN_CHANNEL", "HIDDEN"
};` <br>
Channels are used to control how tokens are processed and which tokens are sent to the lexer. There are two primary channel. Default Channel and Hidden Channel. Default is the standard channel where most tokens are sent. Tokens that are relevant for parsing (like keywords, identifiers, literals, etc.) are usually placed on this channel. Hidden Channel is a special channel used for tokens that are typically not needed during the parsing process but are still necessary for lexical analysis, such as whitespace (WS) or comments. Tokens sent to the hidden channel are ignored by the parser.

## Modes
```
public static String[] modeNames = {
   "DEFAULT_MODE"
};
```
<br>
In ANTLR, modes define different tokenizing behaviors, which can be useful for handling different parts of the language, such as comments, strings, or other special sections that require distinct lexical rules. This particular lexer has only one mode, DEFAULT_MODE. This is the default behavior where most of the lexing rules will be applied

## Rule Names
```
private static String[] makeRuleNames() {
   return new String[] {
      "COLON", "NAME", "ACTION", "SHAPE", "LPAREN", "RPAREN", "COLOR", "WS"
   };
}
```
 <br>
This method defines the rule names that correspond to the token definitions. These rules match patterns in the input text, such as a colon (:), a name, or an action like "create".

## Literal Names
```
private static String[] makeLiteralNames() {
   return new String[] {
      null, "':'", null, "'create'", null, "'('", "')'"
   };
}
```
<br>
These are literal values associated with token types, such as the literal : for the COLON token.

## Symbolic Names
```
private static String[] makeSymbolicNames() {
    return new String[] {
        null, "COLON", "NAME", "ACTION", "SHAPE", "LPAREN", "RPAREN", "COLOR", "WS"
    };
}

``` 
<br>
These symbolic names are used to give human-readable names to tokens like COLON, NAME, ACTION, etc.


## Vocabulary
`public static final Vocabulary VOCABULARY = new VocabularyImpl(_LITERAL_NAMES, _SYMBOLIC_NAMES);` <br>
VOCABULARY is a map between the literal and symbolic names of tokens. This is used by the Lexer to match patterns in the input and return corresponding tokens.


## Overridden Methods:
`getGrammarFileName()` Returns the name of the grammar file (DSL2.g4). <br>
`getRuleNames()`Returns the rule names defined earlier.<br>
`getSerializedATN()` Returns the serialized version of the ATN used for token matching.<br>
`getVocabulary()` Returns the vocabulary of the Lexer (tokens and their names).

## DFA
```
static {
    _decisionToDFA = new DFA[_ATN.getNumberOfDecisions()];
    for (int i = 0; i < _ATN.getNumberOfDecisions(); i++) {
        _decisionToDFA[i] = new DFA(_ATN.getDecisionState(i), i);
    }
}
```
This part sets up the DFA (Deterministic Finite Automaton) for the Lexer, which is used to make decisions about which token to match next.


