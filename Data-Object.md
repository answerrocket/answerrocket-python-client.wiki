# === UNDER CONSTRUCTION ===

# Overview
The `data` object provides access to a variety of data-related features, including executing SQL against a database connection, as well as obtaining information about a dataset and its domain model.

If multiple datasets have the same name and are accessible to the current user, then the first one will be returned.

The following example creates an instance of the Max SDK, gets a reference to the `data` object, and calls the `get_dataset_id()` function.

```
from answer_rocket import AnswerRocketClient

ar = AnswerRocketClient()

data = ar.data

dataset_id = data.get_dataset_id("pasta")
```

# Functions

## execute_sql_query()

Executes a SQL query against the specified database connection.

`execute_sql_query(database_id: UUID, sql_query: str, row_limit: Optional[int]): ExecuteSqlQueryResult`

```
Parameters:
  database_id: The UUID of the database connection.  This can obtained from the Max UI.

  sql_query: The SQL query to execute against the database / schema.
    Note that only SQL _queries_ will be run, and SQL _commands_ (like DROP DATABASE) are not allowed.

Returns:  returns an instance of the ExecuteSqlQueryResult object (see below for details).
```

## get_dataset_id()

Gets a dataset ID by dataset name.  A case-insensitive search is performed on the datasets that the user has access to.

`get_dataset_id(dataset_name: String!): UUID`

```
Parameters:
  dataset_name: The name of the dataset.  A case-insensitive search is performed.

Returns:  the UUID of the matching dataset, or None if not found.
```

## get_domain_object()

## get_domain_object_by_name()
