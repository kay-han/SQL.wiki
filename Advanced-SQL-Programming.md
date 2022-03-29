# WITH Clause
Oracle WITH clause allows you to give a sub-query block name. We call it sub-query refactoring. The SQL WITH clause is used when a sub-query is executed multiple times.

```SQL
WITH
subquery_name
AS
(the aggregation SQL statement)
SELECT
(query naming subquery_name);
```

