# Syntax Errors 
(Will produce an invalid CST)
### 1. Missing Variables
* **Where**: _find statements_, _letting statements_
```text
find: bool
```
```text
letting be int(1..6)
```

# Semantic Errors 
(Will produce a valid CST and AST, now can only detected at runtime, e.g typecheking)
### 1. Keywords used as variable names 
* **Where**: _find statements_, _letting statements_ 

Keyword bool will be passed as a variable node by the tree-sitter 
```text
find bool: bool
```

