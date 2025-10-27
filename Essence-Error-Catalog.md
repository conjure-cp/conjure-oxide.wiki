# Syntax Errors 
(Will produce an invalid CST)

### 1. Missing Token
Description: expected token is absent 
CST: A child node is missing (MISSING variable node is inserted)
Example: missing variable name 
```text
find: bool
```
```text
letting be int(1..6)
```
### 2. Unexpected Token 
Description: a token appears where a different token is expected 
CST: ERROR node containing all the tokens where that failed to match the grammar

Example: missing colon, `int` is unexpected (here x and "int" will be children of the ERROR node)
```text
find x int
```

### 3. Extra Token 
Description: a token appearing after a valid construct is complete
CST: ERROR node containing the extra token
Example: second `)` is extra 
```text
find x: int(1..2))
```

### 4. Invalid Token 
Description: token is malformed or not part of the grammar 
CST: ERROR node with the invalid token 
Example: @int is not a valid token (ERROR node with "@")
```text
find x: @int
```

### 5. Missing Keyword 
Description: expected keywords are absent or misspelled 
CST: ERROR node containing all the tokens where that failed to match the grammar
Example: keyword `be` is missing 
```text
letting x y + z
```

### 6. Unclosed Delimiter 
Description: unmatched or missing closing bracket, parenthesis, brace 
CST: MISSING node ")"
Example: missing `)` 
```text
find x: int(1..2
```

### 6. Unsupported Statements  
Description: statement not recognised by Essence grammar 
Detected: ERROR node at root 
Example:  
```text
print x 
```

### 7. Malformed Construct 
Description: Tokens are valid but the structure does not fit the grammar 
Detected: ERROR node 
Example:` letting` is not a domain 
```text
find x: letting 
```

Example: missing end of the range 
```text
find x: int(1..2)
```

### 8. General Syntax Error
All the other cases that cause an ERROR node in the CST tree. 

# Semantic Errors 
(Will produce a valid CST and AST, now can only detected at runtime, e.g typecheking)

### 1. Keyword Token 
Description: token's name is not allowed  

Example: Keywords used as variable names 
```text
find bool: bool
```

### 2. Omitted Declaration 
Description: variable not declared 

Example: x was not declared before 
```text
such that x
```

### 3. Invalid Domain
Description: logically or mathematically invalid bounds/domain 

Example: a bigger value before smaller 
```text
find x: int(10..5)
```

### 4. Type Mismatch
Description: attempt to do an operation on illegal types 

Example: cannot add integer and boolean 
```text
letting y be true 
find x: int (5..10)
such that 5 + y = 6
```

### 5. Unsafe division
Description: cannot divide/modulo by zero

Example: cannot divide by zero
```text
letting y be 0
find x: int(5..10)
such that x/y= 3
```

### 6. Invalid indexing in tuples and matrices 
Description: Tuples and matrices are indexed from . Negative, zero or index out of bounds is invalid

Example: s tuple index of out bounds
```text
letting s be tuple(0,1,1,0)
letting t be tuple(0,0,0,1)
find a : bool such that a = (s[5] = t[1]) $ true
```

# Possible errors in each type of statement 
## Declarations 
### Find Statement 
(Declaring a decision variable)

Formats: ```text "find" Name ":" Domain ```

Syntax Errors: ALL except Missing Keyword and Unsupported Statements 

Semantic Errors: Keyword Token, Invalid Domain
 

