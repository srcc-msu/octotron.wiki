#### Attributes types

Attribute types must conform to allowed Java types. Other types are not allowed for now.

Python type| Java type 
-----------|----------
string|String
bool|Boolean
long|Long
int|Long
float|Double

Attributes must not start with underscore - such names are reserved for service purpose.

#### Attributes description

Attributes are described by filling a python dictionary. The key declares the attribute name, the value declares the attribute default value and type. Each object will get an individual copy of the specified attributes with exception of static attributes.

#### Static attributes

If an attribute name starts with prefix `_static_`, the attribute is considered to be 'static' attribute. The value of such attribute is stored not individually on each object, but in the special area only once.
All object have access to such attributes and any modification to the static attribute will affect all objects.
Important: static attributes are not updated during execution and some rules will not work for them.

#### Valid/invalid attributes

All attributes are considered to be valid by default, but an attribute can be marked as invalid with special command (see operating a model). Invalid attributes will be ignored when calculating rules or invoking reaction

#### Example of UPS attributes:
```python
ups_snmp_attributes = {
	"type" : "ups",
	"capacity" : 100,

	"_static_capacity_min" :  30,

	"output_status" : "onLine",

	"battery_status" : "",
	"_static_battery_status_ref" : "batteryNormal",
}
```
