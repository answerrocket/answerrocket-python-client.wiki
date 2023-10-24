# Overview
The `data` object provides access to a variety of data-related features, including executing SQL against a database connection, as well as obtaining information about a dataset and its domain model.  For example:

```
from answer_rocket import AnswerRocketClient

ar = AnswerRocketClient()

dataset_id = ar.get_dataset_id("pasta")
```

# Functions

## execute_sql_query()

## get_dataset_id()

Gets a dataset ID by dataset name.  A case-insensitive search is performed on the datasets that the user has access to.

```getDatasetId(datasetName: String!): UUID```

```
  Parameters:
    datasetName: The name of the dataset.  A case-insensitive search is performed.

  Returns:  the UUID of the matching dataset.  Null if not found.
```


## get_domain_object()

## get_domain_object_by_name()
