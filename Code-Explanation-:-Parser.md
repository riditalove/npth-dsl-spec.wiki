## Definition
A parser takes tokens (small pieces of text like words or symbols) and arranges them according to grammar rules to understand the structure of the text. It creates tree like structure based on the rules

## Token Definitions
```
public static final int COLON=1, NAME=2, ACTION=3, SHAPE=4, LPAREN=5, RPAREN=6, COLOR=7, WS=8;
```
These are constants for different types of tokens the parser will recognize, like `COLON`, `NAME`, `ACTION`, `SHAPE` etc

## Grammar Rules
```
public static final int RULE_program = 0, RULE_statements = 1, RULE_statement = 2;
```
These constants define the grammar rules used by the parser. For example:
`RULE_program` : This rule represents the start of a program.
`RULE_statements` : This rule handles a list of statements
`RULE_statement` : This represents a single statement

## Rule Names
```
private static String[] makeRuleNames() {
    return new String[] {
        "program", "statements", "statement"
    };
}
```
This method returns an array of rule names that define the structure of the DSL.

## Vocabulary
```
public static final Vocabulary VOCABULARY = new VocabularyImpl(_LITERAL_NAMES, _SYMBOLIC_NAMES);
```
This defines a vocabulary, which is essentially a map of tokens to their literal and symbolic names. It helps the parser understand which token it is dealing with when parsing the input.

## Program Rule
```
public static class ProgramContext extends ParserRuleContext {
    public StatementsContext statements() {
        return getRuleContext(StatementsContext.class, 0);
    }
}
```
`ProgramContext` represents the top-level structure of the DSL, which starts with a list of statements (statements).
The program() method begins by calling the statements() rule, which processes a list of individual statements.

## Statements Rule
```
public static class StatementsContext extends ParserRuleContext {
    public List<StatementContext> statement() {
        return getRuleContexts(StatementContext.class);
    }
}
```
The `StatementsContext` class represents a list of statements in the DSL. It allows the parser to process multiple statement rules.

## Statement Rule
```
public static class StatementContext extends ParserRuleContext {
    public TerminalNode NAME() { return getToken(DSL2Parser.NAME, 0); }
    public TerminalNode COLON() { return getToken(DSL2Parser.COLON, 0); }
    public TerminalNode ACTION() { return getToken(DSL2Parser.ACTION, 0); }
    public TerminalNode SHAPE() { return getToken(DSL2Parser.SHAPE, 0); }
    public TerminalNode COLOR() { return getToken(DSL2Parser.COLOR, 0); }
    public TerminalNode LPAREN() { return getToken(DSL2Parser.LPAREN, 0); }
    public TerminalNode RPAREN() { return getToken(DSL2Parser.RPAREN, 0); }
}
```
The `StatementContext` class represents a single statement in the DSL.
Each statement starts with a `NAME`, followed by a `COLON`, `ACTION`, and `SHAPE`.
The COLOR and LPAREN (left parenthesis) are optional, and the statement can have nested statements enclosed in RPAREN (right parenthesis).
The `statement` can have nested statements enclosed in `LPAREN` `RPAREN`

## Main Parsing Logic
```
public final ProgramContext program() throws RecognitionException {
    ProgramContext _localctx = new ProgramContext(_ctx, getState());
    enterRule(_localctx, 0, RULE_program);
    try {
        enterOuterAlt(_localctx, 1);
        setState(6);
        statements();
    }
    catch (RecognitionException re) {
        _localctx.exception = re;
        _errHandler.reportError(this, re);
        _errHandler.recover(this, re);
    }
    finally {
        exitRule();
    }
    return _localctx;
}
```
The `program()` method handles parsing the entire program. It first calls the `statements()` rule to process the list of statements.

