Some examples of horizontal rules, with vertical comprehension rules applied (Occurrence representation):

* see [Conjure Horizontal Set Rules](https://github.com/conjure-cp/conjure-oxide/wiki/Conjure-Horizontal-Set-Rules) for representation-independent horizontal set rules.
* Occurrence representation creates a matrix that has the length of the maximum integer value contained in the sets. E.g. a set {1,5,11} will be represented by a matrix of length 11. Each entry in the matrix is a boolean? and represents whether that integer is contained in the set. in the matrix for the set {1,5,11}, the first, fifth and eleventh entry will all be true, all others will be false. 

### solving generalised problem:  "C = A intersect B"
problem:
```
find A,B,C : set of int(0..6)  
such that C = A intersect B
```
1. first set equals is converted to conjunction of subsetEq, applying horizontal Set-eq rule
```
    Answer 1: set-eq: Horizontal rule for set equality
              C = A intersect B
              ~~>
              C subsetEq A intersect B /\ A intersect B subsetEq C
```
2. dealing with the left hand side first, subsetEq is converted into a comprehension, applying horizontal Set-subsetEq rule.
The expression projection "<-" creates a generator, in which the lhs has the type of a member of the rhs. 
This means the body of the and() comprehension must apply to all members (q4) of C. see [Expression Projection] (https://conjure.readthedocs.io/en/latest/bits/keyword/expr_projection.html).
```
Picking the first option: Question 1: C subsetEq A intersect B
                              Context #1: [C subsetEq A intersect B, A intersect B subsetEq C; int(1..2)]
    Answer 1: set-subsetEq: Horizontal rule for set subsetEq
              C subsetEq A intersect B ~~> and([q4 in A intersect B | q4 <- C])
```
3. the inside of the comprehension is simplified, using the definition of the "<-" expression projection in Occurrence representation. 
"q4 <- C" is converted to: all q4 in the length of the matrix (0 to 6) for which the q4th entry in the Occurrence matrix is true. 
```
Picking the first option: Question 1: [q4 in A intersect B | q4 <- C]
                              Context #1: and([q4 in A intersect B | q4 <- C])
                              Context #3: and([q4 in A intersect B | q4 <- C]) /\ A intersect B subsetEq C
    Answer 1: set-comprehension{Occurrence}: Vertical rule for set-comprehension, Occurrence representation
              [q4 in A intersect B | q4 <- C]
              ~~>
              [q4 in A intersect B | q4 : int(0..6), C_Occurrence[q4]] 

Picking the first option: Question 1: [q4 in A intersect B | q4 : int(0..6), C_Occurrence[q4]]
                              Context #1: and([q4 in A intersect B | q4 : int(0..6), C_Occurrence[q4]])
                              Context #3: and([q4 in A intersect B | q4 : int(0..6), C_Occurrence[q4]]) /\ A intersect B subsetEq C
    Answer 1: choose-repr-for-comprehension: Choosing representation for quantified variable q4:
                                                 int(0..6)
```
4. turning "q4 in A intersect B" into a comprehension, applying horizontal Set-in rule. again using the expression projection "<-", to signify that the body of the or() comprehension must apply to at least one member (q5) of A intersect B 
```
Picking the first option: Question 1: q4 in A intersect B
                              Context #1: [q4 in A intersect B | q4 : int(0..6), C_Occurrence[q4]]
                              Context #3: [and([q4 in A intersect B | q4 : int(0..6), C_Occurrence[q4]]), A intersect B subsetEq C; int(1..2)]
    Answer 1: set-in: Horizontal rule for set-in.
              q4 in A intersect B ~~> or([q5 = q4 | q5 <- A intersect B])
```
5. replacing "q5 <- A intersect B" generator with "q5 <- A, q5 in B", applying horizontal Set-intersect rule
```
Picking the first option: Question 1: [q5 = q4 | q5 <- A intersect B]
                              Context #1: or([q5 = q4 | q5 <- A intersect B])
                              Context #3: and([or([q5 = q4 | q5 <- A intersect B]) | q4 : int(0..6), C_Occurrence[q4]])
                              Context #5: and([or([q5 = q4 | q5 <- A intersect B]) | q4 : int(0..6), C_Occurrence[q4]]) /\ A intersect B subsetEq C
    Answer 1: set-intersect: Horizontal rule for set intersection
              [q5 = q4 | q5 <- A intersect B] ~~> [q5 = q4 | q5 <- A, q5 in B]
```
6. 
```
> Picking the first option: Question 1: [q5 = q4 | q5 <- A, q5 in B]
>                               Context #1: or([q5 = q4 | q5 <- A, q5 in B])
>                               Context #3: and([or([q5 = q4 | q5 <- A, q5 in B]) | q4 : int(0..6), C_Occurrence[q4]])
>                               Context #5: and([or([q5 = q4 | q5 <- A, q5 in B]) | q4 : int(0..6), C_Occurrence[q4]]) /\ A intersect B subsetEq C
>     Answer 1: set-comprehension{Occurrence}: Vertical rule for set-comprehension, Occurrence representation
>               [q5 = q4 | q5 <- A, q5 in B]
>               ~~>
>               [q5 = q4 | q5 : int(0..6), A_Occurrence[q5], q5 in B]
```
* comprehension rule for occurrence - Code:
```
> rule_Comprehension :: Rule
> rule_Comprehension = "set-comprehension{Occurrence}" `namedRule` theRule where
>     theRule (Comprehension body gensOrConds) = do
>         (gocBefore, (pat, iPat, s), gocAfter) <- matchFirst gensOrConds $ \ goc -> case goc of
>             Generator (GenInExpr pat@(Single iPat) s) -> return (pat, iPat, matchDefs [opToSet,opToMSet] s)
>             _ -> na "rule_Comprehension"
>         TypeSet{}            <- typeOf s
>         Set_Occurrence       <- representationOf s
>         [m]                  <- downX1 s
>         DomainMatrix index _ <- domainOf m
>         let i = Reference iPat Nothing
>         return
>             ( "Vertical rule for set-comprehension, Occurrence representation"
>             , return $
>                 Comprehension body
>                     $  gocBefore
>                     ++ [ Generator (GenDomainNoRepr pat index)
>                        , Condition [essence| &m[&i] |]
>                        ]
>                     ++ gocAfter
>             )
>     theRule _ = na "rule_Comprehension"
```
* Example:
```
> Picking the first option: Question 1: [q3 in B | q3 <- A]
>                               Context #1: and([q3 in B | q3 <- A])
>     Answer 1: set-comprehension{Occurrence}: Vertical rule for set-comprehension, Occurrence representation
>               [q3 in B | q3 <- A]
>               ~~>
>               [q3 in B | q3 : int(0..6), A_Occurrence[q3]]
```
* set-in rule for occurrence - Code:
```
> rule_In :: Rule
> rule_In = "set-in{Occurrence}" `namedRule` theRule where
>     theRule p = do
>         (x, s)         <- match opIn p
>         TypeSet{}      <- typeOf s
>         Set_Occurrence <- representationOf s
>         [m]            <- downX1 s
>         return
>             ( "Vertical rule for set-in, Occurrence representation"
>             , return $ make opIndexing m x
>             )
```
* Example:
```
> Picking the first option: Question 1: q3 in B
>                               Context #1: [q3 in B | q3 : int(0..6), A_Occurrence[q3]]
>     Answer 1: set-in{Occurrence}: Vertical rule for set-in, Occurrence representation
>               q3 in B ~~> B_Occurrence[q3]
```