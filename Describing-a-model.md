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

### Rules

Rules are described by python dictionary. The key declares attribute name, the value describes the rule itself.
A rule is recalculated every time, when any attribute of the containing object get updated. All predefined rules check that attribute is valid and has been updated since first declaration - otherwise rules will not work and will return a default value.
Attributes, produced by rules, are not different from usual attributes, except being silently updated by rules.
If the rule can not be applied to specified attributes (for example numerical operation on strings) - the execution will be terminated.

#### Example of UPS rules:
```python
ups_snmp_rules = {
	"battery_status_ok" : ArgMatch("battery_status", "_static_battery_status_ref"),

	"ups_capacity_ok" : LowerArgThreshold("capacity", "_static_capacity_min"),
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

### Reactions

Reactions are described as python dictionary: the key is a tuple: `(attribute_name, value)` - the reaction will be executed, when the `attribute_name` value equals to `value`; the value is a reaction.

The reaction declaration described as follows: `Reaction(response_begin, response_end, delay)`
- `response_begin` describes actions that will happen when reaction begins.
- `response_end` describes actions that will happen when reaction ends.
- `delay` is an optional parameter, it allows a reaction to wait `delay` seconds until executing `response_begin` actions

There are 5 predefined classes of responses:
- Info
- Warning
- Danger
- Critical
- Recover

Each class has a predefined set of actions, that will be executed, but it can be extended with custom user actions for each response.

#### Customizing a Response

Each response is described as follows: `Response(description, attrbiutes_to_print)`

Responses are customized by applying chain methods to predefined templates. Each chain method generates a new reaction, accumulating all previous methods, and does not modify the existing ones.

##### method: Log
Chain method `Log(String log_key)` adds an entry to a logfile.

##### method: Exec

Chain method `Exec(String script_key, String... params)` executes a `script_key` script, it will get the specified `params` and 5 predefined parameters: `timestamp`, `reaction status`, `reaction description`, `object attributes`, `parent object attributes`. See (scripts/react_config.sh) and (scripts/react_mail.sh) for example of a simple reaction.

Scripts and logfiles are not filenames directly - model uses a special keys for it. Keys are expanded to corresponding filenames in the configuration file (see operating a model).

##### method: Print

Chain method Print(string... attribute_name) adds more attributes to information, included to the response.

##### method: PrintParent

Chain method PrintParent(string... attribute_name) adds more parent attributes to information, included to the response. Parent is a single object, that has inbound link to the reacting object.

#### Example of a customized reaction
```python
Reaction(Danger("ems contact: fire detected. IMMEDIATE SHUTDOWN STARTED.", "type")
	.Exec("usr_shutdown_now")
	.Exec("usr_sms")
	.PrintPatent(type, ip, descr))
```

#### Example of UPS reactions
```python
ups_snmp_reactions = {
	("ups_capacity_ok", False) :
		Reaction(Critical("ups: capacity is low", "type", "ip", "capacity")
			, Recover("ups: capacity is ok", "type", "ip", "capacity")),

	("battery_status_ok", False) :
		Reaction(Critical("ups: battery status changed", "type", "ip", "battery_status_ok")
			, Recover("ups: battery status is ok", "type", "ip", "battery_status_ok")),

	("output_status", "onLine") :
		Reaction(Recover("ups: status is ok", "type", "ip", "output_status")),

	("output_status", "onBattery") :
		Reaction(Critical("ups: power off, ups is on battery", "type", "ip", "output_status")),

	("output_status", "switchedBypass") :
		Reaction(Info("ups: bypass mode", "type", "ip", "output_status")),
}
```

#### Example of logfile entry (json format)
```json
{ "time":1401115828, "event":"CRITICAL", "msg":"ups battery status changed", "this":{"AID":56,"type":"ups","ip":"192.168.1.23","battery_status":"lowBattery"}, "parent":{}}
```

### Objects
Objects can be created by two functions:

- `CreateObject(attributes, rules, reactions)` returns a simple object (instance of `OctoObject`)
- `CreateObjects(attributes, rules, reactions, count)` returns a list of object (instance of `OctoObjectList`)

Those functions create required object and set them specified attributes, rules and reactions.
Parameter can be either or a single dictionary, as described above, or a list of required dictionaries.

#### Example of object creation:

# -- ups --
```python
upses = CreateObjects(
	[snmp_general_attributes, ups_snmp_attributes]
	, ups_snmp_rules
	, [ups_snmp_reaction, snmp_general_reactions]
	, UPS_COUNT)
```
