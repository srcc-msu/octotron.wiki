Rules are described in a corresponding section of module description. The key declares attribute name, the value describes the rule itself.
A rule is recalculated only when a dependent attribute changes. All predefined rules check that attribute is valid and has been updated since first declaration - otherwise rules will not work and will return a default value.

Attributes, produced by rules, are not different from usual attributes, except being silently updated by rules. 
If the rule can not be applied to specified attributes (for example numerical operation on strings) - the ExceptionModelError will be thrown and execution will be terminated. The model must be consistent and must not have contradictions.

#### Example of UPS rules:
```python
ups_snmp_module = {
	"var" : {
		"battery_status_ok" : ArgMatch("battery_status", "_static_battery_status_ref"),
		"ups_capacity_ok" : LowerArgThreshold("capacity", "_static_capacity_min"),
	}
}
```

#### Table of implemented rules

Some rules use parameter dependency_type, it may be one of the following:
- EDependencyType.SELF - the object itself
- EDependencyType.OUT - neighbors by outgoing links
- EDependencyType.IN - neighbors by incoming links
- EDependencyType.ALL - all neighbors

Some rules have suffix `Aprx`. Such rules are used for comparing numbers with approximation. Ie `a ~= b` <=> `a > b - aprx && a < b + aprx`.

Some rules have version with `Arg` suffix/prefix and without it. If the suffix presents, it means that the rule reads from the graph a required argument, if the suffix absents - the value must be specified directly in the rule.

Rules with `ASoft` suffix are soft aggregation rules - they depend on few other attributes. If some of those attributes are invalid - the rule just skips them.

Rules with `AStrict` suffix are strict aggregation rules - they depend on few other attributes. If some of those attributes are invalid - the rule turns invalid.

Rule | Description | Default value
----|----|---
ASoftDoubleSum(dependency_type, attribute1, attribute2, ..) | Get a sum of all double attributes in the list from objects, specified by the dependency_type | 0.0
ASoftLongSum(dependency_type, attribute1, attribute2, ..) | Get a sum of all long attributes in the list from objects, specified by  the dependency_type | 0
ASoftMatchCount(value, dependency_type, attribute1, attribute2, ..) | Get the number of attributes matching from the list with values matching `value` | 0
ASoftNotMatchCount(String detect_str, Object match) | Get the number of attributes matching from the list with values *NOT* matching `value` | 0
AStrictDoubleSum(dependency_type, attribute1, attribute2, ..) | Get a sum of all double attributes in the list from objects, specified by the dependency_type | 0.0
AStrictLongSum(dependency_type, attribute1, attribute2, ..) | Get a sum of all long attributes in the list from objects, specified by  the dependency_type | 0
AStrictMatchCount(value, dependency_type, attribute1, attribute2, ..) | Get the number of attributes matching from the list with values matching `value` | 0
AStrictNotMatchCount(String detect_str, Object match) | Get the number of attributes matching from the list with values *NOT* matching `value` | 0
ArgMatch(String param, String match_arg) | Check that value of `param` attribute matches the value of `match_arg` attribute, does *NOT* check if `match_arg` is valid | true
ArgMatchAprx(String param, String match_arg, Object aprx) | Check that value of `param` attribute matches the value of `match_arg` attribute with approximation `+-aprx`, does *NOT* check if `match_arg` is valid | true
VarArgMatch(String param, String match_arg) | Check that value of `param` attribute matches the value of `match_arg` attribute, works only if `match_arg` is valid | true
VarArgMatchAprx(String param, String match_arg, Object aprx) | Check that value of `param` attribute matches the value of `match_arg` attribute with approximation `+-aprx`, works only if `match_arg` is valid | true
Speed(String measured_attribute) | Calculates speed of `measured_attribute` = (`value` - `last value`) / (`update time` - `last update time`) | 0.0
ContainsString(String param, String match_str) | Check that `param` attribute's value contains a string `match_str`. Only applicable to string attributes. | false 
LogicalAnd(String... check_list) | Logical `AND` operation for a list of boolean attributes | true
LogicalOr(String... check_list) | Logical `OR` operation for a list of boolean attributes | true
LowerThreshold(String param, Object threshold) | Check if the value of `param` attribute is less than `threshold` | true
LowerArgThreshold(String param, String arg_threshold) | Check if the value of `param` attribute is less than the value of attribute `arg_threshold`, does not check if `arg_threshold` attribute is valid | true
Match(String param, Object match_value) | Check that value of `param` attribute matches the `match_value` | true
MatchAprx(String param, Object match_value, Object aprx) | Check that value of `param` attribute matches the `match_value` with approximation `+-aprx` | true
NotMatch(String param, Object match_value) | Check that value of `param` attribute does *NOT* match the `match_value` | true
UpperThreshold(String param, Object threshold) | Check if the value of `param` attribute is greater than `threshold` | true
UpperArgThreshold(String param, String arg_threshold) | Check if the value of `param` attribute is greater than the value of attribute `arg_threshold`, does not check if `arg_threshold` attribute is valid | true
Interval(name, number1, number2, ...) | Find the position of attribute `name` in intervals, specified by numbers. Numbers must be sorted | -1
ToPct(name, max_value) | Get the pct value for the attribute `name`, basing on max_value | 0
ToArgPct(name, max_value_arg_name) | Get the pct value for the attribute `name`, basing on value of the attribute `max_value_arg_name` | 0