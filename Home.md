# Wals Programming Language 

### WalS Lexer Definition (Tokenization): 
- We decided to use PLY (Python Lex-Yacc) as the lexical analyzer (lexer) for our Python-based programming language, where the lexer function defines a set of tokens using regular expressions in the tokens list and each token corresponds to a specific pattern in the input text, such as identifiers, numbers, operators, etc.
- Regular expressions for each token are defined using the t_<TOKEN> functions.
- The lexer is created using lex.lex().

### Installing PLY on your machine:
```
$ pip install ply
```

### Additional Language Information:
* The evaluate_expression function processes these tokens and performs arithmetic operations based on cooking actions.
* Our program invokes a shell-like interface where users can provide input.

### Token Declaration:
```
('FLOAT', r'\d+\.\d+'),                     # Floating Point Numbers
('INT', r'\d+'),                            # Integer Numbers
('ADD', r'add|Add|ADD'),                    # Addition
('SLICE', r'slice|Slice|SLICE'),            # Subtraction
('MIX', r'mix|Mix|MIX'),                    # Multiplication
('FOLD', r'fold|Fold|FOLD'),                # Division
('PREHEAT', r'preheat|Preheat|PREHEAT'),    # Left Paren
('OVEN', r'oven|Oven|OVEN'),                # Right Paren
('BAKE', r'bake|Bake|BAKE'),                # Newline
('ID', r'[a-zA-Z_]\w*'),                    # String
('WHITESPACE', r'\s+'),                     # Whitespace
('UNKNOWN', r'.'),                          # NOT LISTED
```

### Wals Parser Definition (Grammar Rules):
- Utilizing yacc.py: Our grammar rules are defined using parser functions that describe the structure of our language. Each parser function defines how different parts of the input correspond to different parts of the language's syntax. These rules are defined using the Ply parser generator's syntax. Each rule has a left-hand side (LHS) and a right-hand side (RHS), where the LHS represents the non-terminal symbol being defined, and the RHS represents a sequence of terminals and non-terminals. For example, p_expression_binop defines binary operations like addition, subtraction, etc. Each rule specifies how to construct an abstract syntax tree (AST) node representing the operation. The precedence of operators is also handled to resolve further ambiguities.
- The program enters a loop where it first prompts the user to input text (Wals > ). The input text is tokenized by the lexer, where the tokenized input is parsed by the parser, which constructs an abstract syntax tree (AST) representing the input.
- The parser is built using yacc.yacc().

### Grammar Rules:
```
def p_statement_expr(p):
    '''statement : expression
                 | PRINT LPAREN expression RPAREN'''
    if len(p) == 2:
        p[0] = p[1]
    else:
        p[0] = {"PRINT": p[3]}

def p_expression_binop(p):
    '''expression : expression PLUS expression
                  | expression MINUS expression
                  | expression TIMES expression
                  | expression DIVIDE expression
                  | expression POWER expression'''
    p[0] = {p[2]: [p[1], p[3]]}

def p_expression_unary_minus(p):
    'expression : MINUS expression %prec UMINUS'
    p[0] = {"UMINUS": p[2]}

def p_expression_group(p):
    'expression : LPAREN expression RPAREN'
    p[0] = p[2]

def p_expression_number(p):
    'expression : NUMBER'
    p[0] = p[1]

def p_expression_id(p):
    'expression : ID'
    p[0] = p[1]

def p_expression_assignment(p):
    'expression : ID ASSIGN expression'
    p[0] = {"ASSIGN": [p[1], p[3]]}

def p_expression_increment_decrement(p):
    '''expression : ID INCREMENT
                  | ID DECREMENT'''
    p[0] = {p[2]: p[1]}
```

### Viewing the Parser's Abstract Syntax Tree (AST):
- Run the Wals_Abstract_Syntax_Tree.py file in a separate terminal and input the characters you would like to be displayed in an AST format. This information is stored and displayed utilizing JSON.

### Using Wals_Abstract_Syntax_Tree.py
```
Wals > 10*(2+5)-4^2 
Serialized AST: {"-": [{"*": [10, {"+": [2, 5]}]}, {"^": [4, 2]}]}
```

### Error Handling:
- Error handling functions are defined to handle syntax errors or invalid characters encountered during parsing.

### Exiting the Program:
- The loop continues until the user enters "exit", at which point the program terminates.