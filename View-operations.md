View operations allows to query any information about model state, but do not allow to change anything.
`path` parameter always stands for a [graph query](Graph-query-format)

#### Print operation: `p`
Print attributes of objects or links
- `path` specifies entities to print
- `format` format for printing data (csv, comma, nl, json, jsonp)
- (optional) `attributes` attributes to print, if missing - all attributes will be printed
- (optional) `callback` - specifies the call back for jsonp format, must be specified with jsnop format

There are also separate commands for each attribute type: `p_const`, `p_sensor`, `p_var`.

##### example
```c
# print ip and node names of all nodes in csv format
/view/p?path=obj(type==node)&attributes=ip,node&format=csv

# print all information about rack fans in jsonp format
/view/p?path=obj(type==rack_fan)&format=jsonp&callback=test

# print all sensor in the node
/view/p_sensor?path=obj(node==node-34-01)
```

#### show suppressed reactions: `show_suppressed`
Show all suppressed reactions in the system. 

##### example
```c
/view/show_suppressed
```

#### show reaction: `show_r`
Show all reactions in the system. 
- `format` format for printing data (csv, comma, nl, json, jsonp)

##### example
```c
/view/show_r
```

#### show version: `version`
Show version of the dsl (python api), version of the request processor, version of the core system and neo4j version
- `format` format for printing data (csv, comma, nl, json, jsonp)

##### example
```c
/view/version
```