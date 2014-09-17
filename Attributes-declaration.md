#### Attributes 

Attributes are used to store any data in the model, the stored value can be accessed by attribute's name. 
The value of the attribute mat be changed, but the value type can not be changed after first declaration and can not be renamed.
All attributes, except "static" (see below) belongs to some objects - you can access them only through that object API.

The valid attribute name must include only lowercase and uppercase letters, numbers and underscores. The name must not start with a number and usual user attributes should not start with underscore - such names may be reserved for service purpose. 
Regexp to check user attributes names: `[a-zA-Z][a-zA-Z0-9_]*`
Regexp to check service attributes names: `_[a-zA-Z0-9_]*`

#### Attributes value types

Attribute types must conform to allowed Java types. Other types are not allowed for now.

Python type| Java type 
-----------|----------
string|String
bool|Boolean
long|Long
int|Long
float|Double

#### Attributes types

There are 4 attributes type:

* static - static attribute, that persists in a single state across all objects. Any modification to the static attribute will affect all objects.
* const - constant attribute, that represents some constant, that should not be changed very often. It is stored individually on every object.
* sensor - attribute for storing any sensor values. Sensors - any external inputs.
* var - attribute that is calculated by a rule, should not be modified manually. (see [rules](Rules-declaration) section for details)

#### Attributes description
Attributes are described by filling a corresponding section in a module(see [modules](Objects-creation-and-modular-system) section for details). The key declares the attribute name, the value declares the attribute default value and type. Each object will get an individual copy of the specified attributes with exception of static attributes.

#### Valid/invalid attributes

All attributes are considered to be valid by default, but an attribute can be marked as invalid with special command (see [system control](System-control)). Invalid attributes will be ignored when calculating rules or invoking reaction

#### Example of UPS attributes:
```python
ups_snmp_module = {
	"static" : {
		"static_capacity_min" : 30
	},
	
	"const" : {
		"type" : "ups",
	},

	"sensor" : {
		"capacity" : 100,
	},

	"var" : {
		"ups_capacity_ok" : LowerArgThreshold("capacity", "static_capacity_min"),
	}
}
```