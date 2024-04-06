# Wals Programming Language 

### Installing PLY on your machine:
```
$ pip install ply
```

### WalS Lexer Definition (Tokenization): 
- We decided to use PLY's (Python Lex-Yacc) lex.py as the lexical analyzer (lexer) for our Python-based programming language, where the lexer function defines a set of tokens using regular expressions in the tokens list and each token corresponds to a specific pattern in the input text, such as identifiers, numbers, operators, etc.
- Regular expressions for each token are defined using the t_<TOKEN> functions.
- The lexer is created using lex.lex().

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

### Wals Parser Definition:
- The parser we decided on was yacc.py, which is Ply’s built-in parser generator. Our grammar rules are defined using a series of parser functions, each defining different parts of our language's syntax. Yacc.py defines these rules by utilizing a left-hand side (LHS) and a right-hand side (RHS), where the LHS represents the non-terminal symbol being defined, and the RHS represents a sequence of terminals and non-terminals. For example, p_expression_binop (listed down below) defines binary operations like addition, subtraction, etc. Each rule specifies how to construct an abstract syntax tree (AST) node representing the operation, the precedence of operators is also defined to resolve further ambiguities.
- The program enters a loop where it first prompts the user to input text (Wals > ). The input text is tokenized by the lexer, where the tokenized input is parsed by the parser, which constructs an abstract syntax tree (AST) representing the input.
- The parser is built using yacc.yacc().

### Parsing Definition Example:
* yacc.py uses a tuple ‘p’ containing the components of the matches rule:
* P[0] is reserved for the left side (expression), P[1] and onwards represents the right side (BOOLEAN)
** Grammar Rule for Booleans**
```
def p_expression_boolean(p):
    'expression : BOOLEAN'
    if p[1] == 'true':
        p[0] = True
    else:
        p[0] = False
```

### Parsing Rules:
**1. Precedence**
```
precedence = (
    ('left', 'PLUS', 'MINUS'),
    ('left', 'TIMES', 'DIVIDE'),
    ('right', 'UMINUS'),  # Unary minus operator
    ('right', 'POWER'),
    ('nonassoc', 'EQ', 'NEQ', 'LT', 'LTE', 'GT', 'GTE'),  # Comparison operators
    ('left', 'AND'),  # Logical AND
    ('left', 'OR'),   # Logical OR
    ('right', 'NOT'),  # Logical NOT
)
```

### Arithmetic Parsing Rules Example:
**2. Grammar Rules**
```
def p_expression_binop(p):
    '''expression : expression PLUS expression
                  | expression MINUS expression
                  | expression TIMES expression
                  | expression DIVIDE expression
                  | expression POWER expression
                  | expression EQ expression
                  | expression NEQ expression
                  | expression LT expression
                  | expression LTE expression
                  | expression GT expression
                  | expression GTE expression
                  | expression AND expression
                  | expression OR expression'''
    if p[2] == '+':
        p[0] = p[1] + p[3]
    elif p[2] == '-':
        p[0] = p[1] - p[3]
    elif p[2] == '*':
        p[0] = p[1] * p[3]
    elif p[2] == '/':
        p[0] = p[1] / p[3]
    elif p[2] == '**':
        p[0] = p[1] ** p[3]
    elif p[2] == '==':
        p[0] = p[1] == p[3]
    elif p[2] == '!=':
        p[0] = p[1] != p[3]
    elif p[2] == '<':
        p[0] = p[1] < p[3]
    elif p[2] == '<=':
        p[0] = p[1] <= p[3]
    elif p[2] == '>':
        p[0] = p[1] > p[3]
    elif p[2] == '>=':
        p[0] = p[1] >= p[3]
    elif p[2] == '&&':
        p[0] = p[1] and p[3]
    elif p[2] == '||':
        p[0] = p[1] or p[3]
```

### Viewing the Parser's Abstract Syntax Tree (AST):
- Run the Wals_Abstract_Syntax_Tree.py file in a separate terminal and input the characters to be displayed in an AST format. The user input starts off as an unserialization of tokens produced by the lexer then serializes them to produce an AST by the parser and displayed utilizing JSON. 

### Using Wals_Abstract_Syntax_Tree.py
```
Wals > 10 * (2 + 5) - 4^2 
Serialized AST: {"-": [{"*": [10, {"+": [2, 5]}]}, {"^": [4, 2]}]}
```

### Variable Declaration and Handling:
* Variables are stored in a dictionary, where their corresponding names and values are held during runtime.

**Variable Handling**
```
Wals > x = 5
5
Wals > y = 10
10
Wals > z = x + y
15
Wals > print(z)
15
```

### Error Handling:
- Error handling functions defined to handle syntax errors or invalid characters encountered during parsing.

### Exiting the Program:
- The loop continues until the user enters "exit", at which point the program terminates.

### Additional Language Information:
* The evaluate_expression function processes these tokens and performs arithmetic operations based on cooking actions.
* Our program invokes a shell-like interface where users can provide repeated input.