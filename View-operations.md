View operations allows to query any information about model state, but do not allow to change anything.
`path` parameter always stands for a [graph query](Graph-query-format)

#### Print operation `p`
Print attributes of objects or links
- `path` specifies entities to print
- `format` format for printing data (csv, comma, nl, json, jsonp)
- (optional) `attributes` attributes to print, if missing - all attributes will be printed
- (optional) `callback` - specifies the call back for jsonp format, must be specified with jsnop format

##### example
```c
# print ip and node names of all nodes in csv format
/view/p?path=obj(type==node)&attributes=ip,node&format=csv

# print all information about rack fans in jsonp format
/view/p?path=obj(type==rack_fan)&format=jsonp&callback=test
```
#### Special print operation(debug purpose) `p_spec`
Print all information about entites - attributes, reactions, rules, markers
- `path` specifies objects to print

##### example
```c
# print all special information about node
/view/p_spec?path=obj(node==node-34-01)
```

#### show markers `show_m`
Show on markers in the system. 

##### example
```c
/view/show_m
```

#### show markers `show_r`
Show all reactions in the system. 
- `format` format for printing data (csv, comma, nl, json, jsonp)

##### example
```c
/view/show_r
```

#### show markers `version`
Show version of the dsl (python api), version of the request processor and version of the core system
- `format` format for printing data (csv, comma, nl, json, jsonp)

##### example
```c
/view/version
```

#### Export graph information `export`
Export the graph information in specific format.
- `format` currently only supported format is dot (graphviz)

##### example
```c
/view/export?format=dot
```
