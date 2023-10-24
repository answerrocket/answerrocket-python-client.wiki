# Overview
The `data` object provides access to a variety of data-related features, including executing SQL against a database connection, as well as obtaining information about a dataset and its domain model.

# Functions

## executeSqlQuery()

## getDatasetId()

Gets a dataset ID by dataset name.  A case-insensitive search is performed on the datasets that the user has access to.

```getDatasetId(datasetName: String!): UUID```

```
  Parameters:
    datasetName: The name of the dataset.  A case-insensitive search is performed.

  Returns:  the UUID of the matching dataset.  Null if not found.
```


## getDomainObject()

## getDomainObjectByName()
