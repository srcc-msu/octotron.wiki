View operations allows to query any information about model state, but do not allow to change anything.
`path` parameter always stands for a [graph query](Graph-query-format).

All operations support(or will do so) `v` parameter for verbose output

By default all information will be shown in formatted `json` format. If you pass callback parameter - you will get output in not formatted `jsonp` format.

#### Show all attributes of entity: `entity`
Show attributes of objects or links.
- `path` specifies entities to print
- `type` allows to show attributes only of one type (const, sensor, var, trigger, reaction)

##### example
```c
# show all attributes in json
/view/entity?path=obj(type==node)

# show all attributes in jsonp format
/view/entity?path=obj(type==rack_fan)&callback=test

# show all sensors on the node
/view/entity?path=obj(node==node-34-01)&type=sensor
```

#### Show some attributes on objects: `attributes`
Shows selected attributes on objects, allows to format them in csv format.
- `format` format for output (csv, json, jsonp)
- `names` list of attribute`s names to show

##### example
```c
# show temperatures and ip of all rkp in json format
/view/attributes?path=obj(type==rkp)&names=ip,temperature

# show all nodes, that failed ssh check in csv format
/view/attributes?path=obj(node).q(ssh==false)&names=ip,ssh,ping&format=csv
```

#### Show suppressed reactions: `suppressed`
Show all suppressed reactions in the system. 

##### example
```c
/view/suppressed
```

#### Show version: `version`
Show version of the dsl (python api), version of the request processor, version of the core system and neo4j version

##### example
```c
/view/version
```

#### Show sensors information: `import_map`
Show all sensors in path with timeouts in csv format.
- `names` (optional) additional attributes to be included into output

##### example
```c
/view/import_map?path=obj(type==ups)
/view/import_map?path=obj(type==rkp)&names=_id
```

#### Count entities: `Count`
Return count of objects, mathing the `path`. Plain number - not in json, TODO: fix.

##### example
```c
/view/count?path=obj(type==rkp)
```