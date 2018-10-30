The left column is all the available operators you can use for Expression, the right column is the corresponding SQL statement.

| Operator | SQL statement |
| --- | --- |
| EQUAL | = |
| NOT_EQUAL | != |
| GREATER_THAN | > |
| LESS_THAN | < |
| GREATER_THAN_EQUAL | >= |
| LESS_THAN_EQUAL | <= |
| STARTS_WITH | LIKE 'XXX%' |
| ENDS_WITH | LIKE '%XXX' |
| CONTAINS | LIKE '%XXX%' |
| IN | IN ('XXX', 'YYY', 'ZZZ') |

#### Example for IN operator
For using IN operator, you just need to pass a list of objects or an array of objects into an ```Expression``` as value, like:
```java
new Expression("firstName", Expression.IN, Arrays.asList("John", "Mary", "Tony"));
new Expression("firstName", Expression.IN, new String[] {"John", "Mary", "Tony"});
```