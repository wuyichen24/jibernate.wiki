### Complement
In boolean algebra, you can get the complement of an expression, like
```
!E
```

In this project, you can also complement an Expression, whatever it is simple or compound, like
```java
Expression expr = new Expression("firstName", Expression.EQUAL, "John")
expr.complement();
```

If you complement a compound Expression, you have an option for distributing the complement into sub-expressions or not, like 
```java
complement(boolean distribute);
```
If you want to distribute the complement into sub-expressions, this operations will be applied the DeMorgan's Law for distributing the complement into sub-expressions, like
```
!(P * Q) <==> !P + !Q
!(P + Q) <==> !P * !Q
```
(* is AND, + is OR)

---
### Priority
In boolean algebra, AND operator has higher priority than OR operator, like
```
A * B + C * D    // A * B and the C * D will be evaluated first
```
 In this project, you can put a compound expression into an expression to define your evaluation priority, like add a parenthesis, for example
```java
Expression exprA = ...
Expression exprB = ...
Expression exprC = ...
Expression exprD = ...
exprA.and(exprB.or(exprC)).and(exprD)   // exprA * (exprB + exprC) * exprC
```
So in this case, the exprB + exprC will be evaluated first.