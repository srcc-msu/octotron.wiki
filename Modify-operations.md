Modification operations allow to change any data in the model.
Important moment - import operations perform a strict type checking and terminate the system if some types mismatch(ie importing double value to integer attribute), you could face with , you should check your import system or model description in that case. That is intended decision to avoid incorrect behavior, caused by implicit errors.

#### Import request: `import`
Add specified data to the import queue, such update will cause recalculation of rules and invocation of reactions.
Note: import does not produce a result immediately, the request is queued and will be executed after completion of earlier request.
- `path` - object to be updated
- `name` - name of the attribute to be updated
- `value` - new value, must be same type as previous

##### example
```c
/modify/import?path=obj(node==node-34-01)&name=node_check&value=false
```

#### Trigger activation request: `activate`
Add trigger activation to task queue, such update will cause recalculation of dependent attributes and invocation of reactions.
Note: activation does not produce a result immediately, the request is queued and will be executed after completion of earlier request.
- `path` - object to be updated
- `name` - name of the attribute to be updated

##### example
```c
/modify/activate?path=obj(node==node-34-01)&name=disk_error
```
#### Invalidation/validation of an attribute: `set_valid` `set_invalid`
Mark the attribute as valid or invalid, invalid attributes are ignored when calculating rules. If the rule depends on invalid attribute - it will return a default value.
- `name` name of the attributes to be changed

##### example
```c
/modify/set_valid?path=obj(ip==192.168.1.3)&name=contact
/modify/set_invalid?path=obj(node==node-34-01)&name=temp
```

#### Suppress/unsuppress reaction: `suppress` `unsuppress`
Suppressing reaction will prevent it from executing, when all required triggers are ready.
Suppressed reaction will still occur in log file.

- `name` name of the reaction to be suppressed
- `description` (optional) string description for suppressed reaction

##### example
```c
/modify/suppress?path=obj(ip==192.168.1.3)&name=notify_ping_failed&description=spam
/modify/unsuppress?path=obj(node==node-34-01)&name=notify_disk_error
```