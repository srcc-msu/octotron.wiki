To describe a model you need to describe all attributes, rules and reaction, assign them to objects and connect objects by links.

### Attributes

#### Attributes types

The attribute types must conform to allowed Java types with one restriction, Integers and Longs will be converted to Long type. Other types are not allowed for now. Allowed types:

Python type| Java type 
-----------|----------
StringType|String
BooleanType|Boolean
LongType|Long
IntegerType|Long

#### Attributes description

Attributes are described by filling a python dictionary. The key declares an attribute name, the value declare an attribute default value and type. Each object will get an individual copy of the specified attributes with and exception of static attributes.

#### Static attributes

If an attribute name starts with prefiex "_static_", the attribute is considered to be 'static' attribute. The value of such attribute is stored not individually on each object, but in the special area only once.
All object have access to such attributes, but any modification to the static attribute will affect all objects.

```python
head_node_attributes = {
	"type" : "head_node",
	"ssh_access" : True,
	"users" : 0,

	"_static_users_min" : 4
}
```

### Rules


### Objects
Objects can be created by two functions:

CreateObject(rules, )