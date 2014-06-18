All operations on a running model are performed with http requests.
All request are divided in 3 categories and you may provide a separate authentication details for them(see [configuration file](Configuration-file)).

Some operations requires a graph query(usually `path` parameter), see [this page](Graph-query-format) for query format.

Types of operations:
- [View operations](View-operations)
- [Modify operations](Modify-operations)
- [Control operations](Control-operations)


#### Example of operations
- http://127.0.0.1:4448/view/version
- http://127.0.0.1:4448/control/selftest
- http://127.0.0.1:4448/modify/import?path=obj(node==node-34-01)&name=node_check&value=false
