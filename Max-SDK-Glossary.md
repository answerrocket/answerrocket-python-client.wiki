# Domain Model

## RQL

RQL, or Rocket Query Language, is a SQL-like language that can be used to query a dataset's domain model.  A RQL query gets turned into SQL for the dbms being queried.

For example, the following is a simple RQL query that gets total sales for the year 2023 by region:

```
@out transactions.amount
where date.year = 2023
group by region
```
