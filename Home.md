# Wals Programming Language 

### WalS Lexical Analyser: 
- We decided to use a manually implemented lexical analyzer (lexer) for our programming language, where the lexer function takes a string of input text and breaks it down into tokens based on predefined patterns. Our lexer follows a manual approach to tokenization, where we explicitly define the token types and their corresponding patterns. This approach gives us complete control over the tokenization process and allows for ease of customization. Each token consists of a token type (INT, FLOAT, ADD, etc.) and its corresponding value in the input text.  

### Additional Information:
* The evaluate_expression function processes these tokens and performs arithmetic operations based on cooking actions.
* Runs a shell-like interface where users can input cooking instructions, which are then tokenized and evaluated.

### Token Definitions:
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