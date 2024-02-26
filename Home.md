# Wals Programming Language 

### Tokens:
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

### Code Examples:
**1. Addition and Subtraction**
```
3 add 3 slice 2
12.0
```
**2. Addition and Subtraction**
```
10 mix 2 fold 5
4.0
```
**3. Handling Decimal Numbers (Float)**
```
2.5 mix 3.5 slice 3 
5.75
```