#### Attributes 

Attributes are used to store any data in the model, the stored value can be accessed by attribute's name. 
The value of the attribute may be changed, but the value type can not be changed after first declaration and the attribute can not be renamed.
All attributes belong to some objects - you can access them only through that object's API.

The valid attribute name must include only lowercase and uppercase letters, numbers and underscores. The name must not start with a number and usual user attributes should not start with underscore - such names may be reserved for service purpose. 
Regexp to check user attributes names: `[a-zA-Z][a-zA-Z0-9_]*`
Regexp to check service attributes names: `_[a-zA-Z0-9_]*`

#### Attributes value types

Attribute types must conform to allowed Java types. Other types are not allowed for now. Only allowed types are: String, Boolean, Long, Double.

#### Attributes types

There are 5 attributes type:

* static - static attribute, that persists in a single state across all objects. Any modification to the static attribute will affect all objects.
* const - constant attribute, that represents some constant, that should not be changed very often. It is stored individually on every object.
* sensor - attribute for storing any sensor values. Sensors - any external inputs.
* var - attribute that is calculated by a rule, should not be modified manually. (see [rules](Rules-declaration) section for details)
* trigger - attribute that acts like a boolean var attribute. It is intentionally separated from vars - only triggers may be used in reactions conditions.

#### Attributes description
Attributes are described by filling a corresponding section in a module(see [modules](Objects-creation-and-modular-system) section for details). The key declares the attribute name, the value declares the attribute default value and type. Each object will get an individual copy of the specified attributes with exception of static attributes.

#### Valid/invalid attributes
Valid/invalid is a special flag, assigned to attribute by API (see [system control](System-control)).
At the beginning attributes is treated as invalid, until it gets a first update through `import` operation. After the first update only the flag flag will be checked.

Invalid attributes will be ignored when calculating rules or invoking reaction. 

#### Example of UPS attributes:
```python
ups_snmp_module = {
	"static" : {
		"capacity_min" : 30
	},

	"const" : {
		"type" : "ups",
	},

	"sensor" : {
		"capacity" : Long(),
	},

	"var" : {
		"capacity_speed" : Speed("capacity"),
	},

	"trigger" : {
		"low_capacity" : LTArg("capacity", "capacity_min"),
	}
}
```