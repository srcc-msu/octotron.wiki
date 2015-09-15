Objects can be created by two functions:

`CreateObject(modules)` returns a single object (instance of `ModelObject`)
`CreateObjects(count, modules)` returns a list of object (instance of `ModelObjectList`)

Those functions create required objects and assign to them attributes, rules and reactions from modules. 

####Modular system

Modules are python dictionaries, that contain special entries with next keys:
* "static" - see [Attributes](Attributes-declaration)
* "const" - see [Attributes](Attributes-declaration)
* "sensor" - see [Attributes](Attributes-declaration)
* "var" - see [Rules](Rules-declaration)
* "trigger" - see [Triggers](Triggers-declaration)
* "react" - see [Reactions](Reactions-declaration)

You may pass any amount of modules to object creation functions - they will be merged together. We provide some modules in octopy_lib, you may describe your own modules, or declare them in-place, see [sample](/srcc-msu/octotron/tree/master/sample_model/sample.py) and [sample_lib](/srcc-msu/octotron/tree/master/sample_model/sample_lib.py)

####Example of object creation with in-place module declaration:

```python
upses = CreateObjects(UPS_COUNT, ups_library_module, {
    "const" : { "type" : "ups", "ip" : "192.168.1.1" },
    "sensor" : { "ups_errors" : Long() },
    "trigger" : { "ups_errors" : GT("ups_errors", 0) }
    "react" : { "notify" : Reaction().On("ups_errors").Begin(Danger("UPS error, ip: {ip}")) }
})
```