All operations on a running model are performed with http requests.
All request are divided in 3 categories and you may provide a separate authentication details for them(see [configuration file](Configuration-file)).

Some operations requires a grap query(usually `path` parameter), see [this page](Graph-query-format) for query format.

Types of operations:
- [View operations](View-operations)
- [Modify operations](Modify-operations)
- [Control operations](Control-operations)