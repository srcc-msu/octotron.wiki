View operations allows to query any information about model state, but do not allow to change anything.
`path` parameter always stands for a [graph query](Graph-query-format).

All operations support(or will do so) `v` parameter for verbose output

By default all information will be shown in formatted `json` format. If you pass callback parameter - you will get output in not formatted `jsonp` format.

#### Show all attributes of entity: `entity`
Show attributes of objects or links.
- `path` specifies entities to print
- `type` allows to show attributes only of one type (const, sensor, var)

##### example
```c
# show all attributes in json
/view/entity?path=obj(type==node)

# show all attributes in jsonp format
/view/entity?path=obj(type==rack_fan)&callback=test

# show all sensors on the node
/view/entity?path=obj(node==node-34-01)&type=sensor
```

#### show suppressed reactions: `suppressed`
Show all suppressed reactions in the system. 

##### example
```c
/view/suppressed
```

#### show reaction: `reaction`
Show all reactions on specified object

##### example
```c
/view/reaction?path=obj(node==node-54-01)
```

#### show version: `version`
Show version of the dsl (python api), version of the request processor, version of the core system and neo4j version

##### example
```c
/view/version
```