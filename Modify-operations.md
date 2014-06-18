Modification operations allow to change any data in the model.
Important moment - import operations perform a strict type checking and terminate the system if some types mismatch(ie importing double value to integer attribute), you could face with , you should check your import system or model description in that case. That is intended decision to avoid incorrect behavior, caused by implicit errors.

#### Import request `import`
Add specified data to the import queue, such update will cause recalculation of rules and invocation of reactions.
Note: import does not produce a result immediately, the import request is queued and will be executed after completion of earlier request.
- `path` - object to be updated
- `name` - name of the attribute to be updated
- `value` - new value, must be same type as previous

##### example
```c
/modify/import?path=obj(node==node-34-01)&name=node_check&value=false
```

#### Operation on static objects `static`
Show or changes a static attribute. If value is not set, the attribute will be printed, otherwise - updated.
This operation does not cause recalculation of rules or invocation of reactions.
- `name` - name of the attribute
- (optional) `value` - new value for the attribute

##### example
```c
/modify/static?name=_static_cpu_temp_threshold
/modify/static?name=_static_rack_max_humidity_threshold&value=80
```

#### Invalidation/validation of an attribute `set_valid` `set_invalid`
Mark the attribute as valid or invalid, invalid attributes are ignored when calculating rules. If the rule depends on invalid attribute - it will return a default value.
- `name` name of the attributes to be changed

##### example
```c
/modify/set_valid?path=obj(ip==192.168.1.3)&name=contact
/modify/set_invalid?path=obj(node==node-34-01)&name=temp
```
