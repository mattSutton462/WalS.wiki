# WalS Programming Language Weekly Progression
   * Summarizes the project's weekly progression and plans for the week to come.

### Completed:
   * Decided on a name for our programming language: WalS
   * Picked our lexical analyzer generals of choice: PLY (Python Lex-Yacc)
   * Designing and building the lexical analyzer (scanner/lexer) for our programming language.

### Expected Future Progression:   
   * Designing and building the parser for our programming language

### Tokens
```
('QTY', r'\d+'),
('+', r'add|Add|ADD'),
('-', r'slice|Slice|SLICE'),
('*', r'mix|,Mix|MIX'),
('/', r'fold|Fold|FOLD'),
('(', r'preheat|Preheat|PREHEAT'),
(')', r'oven|Oven|OVEN'),
('\n', r'bake|Bake|BAKE'),
('ID', r'[a-zA-Z_]\w*'),
('WHITESPACE', r'\s+'),
('UNKNOWN', r'.')
```

### Code Examples:
```
// 3*(5-3)
3 mix Preheat 5 slice 3 Oven BAKE
```