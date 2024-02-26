# Wals Programming Language 

### Tokens:
```
('FLOAT', r'\d+\.\d+'),
('INT', r'\d+'),
('ADD', r'add|Add|ADD'),
('SLICE', r'slice|Slice|SLICE'),
('MIX', r'mix|Mix|MIX'),
('FOLD', r'fold|Fold|FOLD'),
('PREHEAT', r'preheat|Preheat|PREHEAT'),
('OVEN', r'oven|Oven|OVEN'),
('BAKE', r'bake|Bake|BAKE'),
('ID', r'[a-zA-Z_]\w*'),
('WHITESPACE', r'\s+'),
('UNKNOWN', r'.'),
```

### Code Examples:
**1. Addition and Subtraction**
```
3 add 3 slice 2
12.0
```