# Wals Programming Language 

### WalS Lexical Analyser: 
- We decided to use PLY (Python Lex-Yacc) as the lexical analyzer (lexer) for our Python-based programming language, where the lexer function takes a string of input text and breaks it down into tokens based on predefined patterns. Ply's lexer follows a manual approach to tokenization, where we explicitly define the token types and their corresponding patterns. This gives us complete control over the tokenization process and allows for ease of customization. Each token consists of a token type (INT, FLOAT, ADD, etc.) and its corresponding value in the input text.  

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

### Wals Parser Generator:
- 

### Viewing the Parser's Abstract Syntax Tree (AST):
- Run the Wals_Abstract_Syntax_Tree.py file in a separate terminal and input the characters you would like to be displayed in an AST format. This information is stored and displayed utilizing JSON.

### Wals_Abstract_Syntax_Tree.py
```
Wals > 10*(2+5)-4^2 
Serialized AST: {"-": [{"*": [10, {"+": [2, 5]}]}, {"^": [4, 2]}]}
```