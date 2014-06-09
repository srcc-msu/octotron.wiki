To describe a model you need to describe all attributes, rules and reaction, assign them to objects and connect objects by links.

### Attributes

#### Attributes types

The attribute types must conform to allowed Java types. Other types are not allowed for now.

Python type| Java type 
-----------|----------
string|String
bool|Boolean
long|Long
int|Long
float|Double

#### Attributes description

Attributes are described by filling a python dictionary. The key declares an attribute name, the value declare an attribute default value and type. Each object will get an individual copy of the specified attributes with and exception of static attributes.

#### Static attributes

If an attribute name starts with prefix `_static_`, the attribute is considered to be 'static' attribute. The value of such attribute is stored not individually on each object, but in the special area only once.
All object have access to such attributes and any modification to the static attribute will affect all objects.
Important: static attributes are not updated during execution and some rules will not work for them.

#### Valid/invalid attributes

All attributes are considered to be valid by default, but an attribute can be marked as invalid with special command (see operating a model). Invalid attributes will be ignored when calculating rules or invoking reaction


#### Sample

The sample declares a few attributes for object head node:
```python
ups_snmp_attributes = {
	"type" : "ups",
	"capacity" : 100,
	"temperature" : 0,

	"_static_capacity_min" :  30,
	"_static_ups_temperature_max" :  40,

	"output_status" : "",

	"battery_status" : "",
	"_static_battery_status_ref" : "batteryNormal",
}
```

### Rules

Rules are described by python dictionary. The key declares attribute name, the value describes the rule itself.
A rule is recalculated every time, when any attribute of the containing object get updated. All predefined rules check that attribute is valid and has been updated since first declaration - otherwise rules will not work and will return a default value.
Attributes, produced by rules, are not different from usual attributes, except being silently updated by rules.
If the rule can not be applied to specified attributes (for example numerical operation on strings) - the execution will be terminated.

#### Sample

The sample declares few rules for UPS object:
```python
ups_snmp_rules = {
	"battery_status_ok" : ArgMatch("battery_status", "_static_battery_status_ref"),

	"ups_capacity_ok" : LowerArgThreshold("capacity", "_static_capacity_min"),
	"ups_temp_ok" : UpperArgThreshold("temp", "_static_ups_temp_max"),
}
```

#### Table of implemented rules
Rule | Description | Default value
----|----|---
AggregateDoubleSum(String detect_str) | Get a sum of all double attributes matching the `detect_str` from out-neighbors | 0.0
AggregateLongSum(String detect_str) | Get a sum of all long attributes matching the `detect_str` from out-neighbors | 0
AggregateMatch(String detect_str, Object match) | Get the number of all attributes matching the `detect_str` with values matching `match` | 0
AggregateNotMatch(String detect_str, Object match) | Get the number of all attributes matching the `detect_str` with values *NOT* matching `match` | 0
ArgMatch(String param, String match_arg) | Check that value of `param` attribute matches the value of `match_arg` attribute, does *NOT* check if `match_arg` is valid | true
ArgMatchAprx(String param, String match_arg, Object aprx) | Check that value of `param` attribute matches the value of `match_arg` attribute with approximation `aprx`, does *NOT* check if `match_arg` is valid | true
VarArgMatch(String param, String match_arg) | Check that value of `param` attribute matches the value of `match_arg` attribute, works only if `match_arg` is valid | true
VarArgMatchAprx(String param, String match_arg, Object aprx) | Check that value of `param` attribute matches the value of `match_arg` attribute with approximation `aprx`, works only if `match_arg` is valid | true
CalcSpeed(String measured_attribute) | Calculates instantaneous speed of `measured_attribute` = (`value` - `last value`) / (`update time` - `last update time`) | 0.0
Changed(String measured_attribute) | Check if the value has changed since last update | false
ContainsString(String param, String match_str) | Check that `param` attribute's value contains a string `match_str` | false 
LogicalAnd(String... check_list) | Logical `AND` operation for a list of boolean attributes | true
LogicalOr(String... check_list) | Logical `OR` operation for a list of boolean attributes | true
LowerThreshold(String param, Object threshold) | Check if the value of `param` attribute is less than `threshold` | true
LowerArgThreshold(String param, String arg_threshold) | Check if the value of `param` attribute is less than the value of attribute `arg_threshold`, does not check if `arg_threshold` attribute is valid | true
Match(String param, Object match_value) | Check that value of `param` attribute matches the `match_value` | true
MatchAprx(String param, Object match_value, Object aprx) | Check that value of `param` attribute matches the `match_value` with approximation `aprx` | true
NotMatch(String param, Object match_value) | Check that value of `param` attribute does *NOT* match the `match_value` | true
UpdatedRecently(String measured_attribute, long threshold) | Check that value of `measured_attribute` has been update in last `threshold` seconds | false
UpperThreshold(String param, Object threshold) | Check if the value of `param` attribute is greater than `threshold` | true
UpperArgThreshold(String param, String arg_threshold) | Check if the value of `param` attribute is greater than the value of attribute `arg_threshold`, does not check if `arg_threshold` attribute is valid | true

### Objects
Objects can be created by two functions:

CreateObject(rules, )