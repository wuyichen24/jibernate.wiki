### Simple Expression
In normal SQL query statment, the where clause is the place to set the criteria of your query for limiting the set of results. For this project, we use ```Expression``` to reposent the criteria of your query, like:

```sql
	select * from student where firstName = 'John' 
```
is same as
```java
	new Expression("firstName", Expression.EQUAL, "John");
```

A simple expression consists of 3 parameters
- subject
- operator
- value

Please note that
- Subject is the field name in Java entity class, not the column name in the table that entity class mapped to.
- Operator should be one of the defined operators in the Expression.

---
### Compound Expression
Two or more expressions can be combined as a compound expression by AND operator or OR operator. In the code, you can call ```Expression.and()``` method or ```Expression.or()``` method for building a compound expression, like 
```java
new Expression("firstName", Expression.EQUAL, "John").and("age", Expression.EQUAL, 23);           // firstName = 'John' and age = 23
new Expression("firstName", Expression.EQUAL, "John").or("firstName", Expression.EQUAL, "Mary");  // firstName = 'John' or firstName = 'Mary'
```
Please note that after an expression becomes a compound expression, ```getSubject()```, ```getOperator()``` and ```getValue()``` will return ```null``` value, because of it doesn't represent a simple expression anymore.  

For a compound expression, it maintains a list of sub-expressions with operators, like 
```
List = [ExprA, Optr1, ExprB, Optr2, ExprC, Optr3, ExprD]
```
So any sub-expression or operator can be retrieved by specifying the expression index. The expression index is the index for the list which considers just the sub-expressions only from the mixed list of sub-expressions and operators, like
```
Expr = [ExprA, ExprB, ExprC, ExprD]
```
So ```getSubExpression(0)``` will return ```ExprA```, ```getSubExpression(1)``` will return ```ExprB```, ```getSubExpression(2)``` will return ```ExprC``` and so forth. Also ```getOperator(0, SIDE_RIGHT)``` will return ```Optr1``` and ```getOperator(2, SIDE_LEFT)``` will return ```Optr2``` and so forth.

#### More useful methods for compound expressions
| (public) Method | Description |
| ------------- | ------------- |
| ```java
boolean isCompound()
```  | Check an expression is a simple or compound. |
| ```int getNumberOfSubExpression()```  | Get the number of the sub-expressions. |
| ```Expression getSubExpression(int index)``` | Get the sub-expression by expression index. |
| ```String getOperator(int index)``` | Get the operator on the left side of the sub-expression specified by expression index. |
| ```String getOperator(int index, int side)``` | Get the operator on the left or right side of the sub-expression specified by expression index. |
| ```Expression findSubExpression(String subject)``` | Find the sub-expression by subject. |