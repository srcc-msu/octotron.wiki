Reactions are described in corresponding section of module as python dictionary : the key is a match type: `Type(attribute_name, attribute_value)`. `Type` may be one of `Equals` and `NotEquals`. The reaction will be executed, when the `attribute_name` value equals/not equals to `attribute_value`; the value is the reaction.
By default the response will be called only once, when the 'fail' occurs first time. Any consequent 'fails' will not cause the response. A single 'good' state will allow the response to be called again. This behavior may be changed with `Repeatable(True)` modification (see below).

`Good Fail Fail Fail Fail` - response will be called only once.
`Good Fail Fail Good Fail` - response will be called two times.

The reaction is declared as follows: `response_begin` or `(response_begin, response_end)`
- `response_begin` describes actions that will happen when reaction begins.
- `response_end` describes actions that will happen when reaction ends. Nothing will be called if it is missing.

The reaction condition may be modified by special conditions:
* Delay(N) - the response will not not be called, if the condition will not persist for N or more seconds.
* Repeat(N) - the response will not not be called, if the condition will not happen N or more times.
* Repeatable(True|False) - the response will every time, when the 'fail' repeats, regardless if it is first time or not.

There are 5 predefined classes of responses:
- Info
- Warning
- Danger
- Critical
- Recover

Each class has a predefined set of actions, that will be executed, but it can be extended with custom user actions for each response.

#### Customizing a response

Each response is described as follows: `Response(description, attributes_to_print)`

Responses are customized by applying chain methods to predefined templates. Each chain method generates a new response, accumulating all previous methods, and does not modify the existing response.

##### method: Log
Chain method `Log(String log_key)` adds an entry to a logfile in json format.

##### method: Exec

Chain method `Exec(String script_key, String... params)` executes a `script_key` script, it will get the specified `params` and 5 predefined parameters: `timestamp`, `reaction status`, `reaction description`, `object attributes`, `parent object attributes`. See [scripts/react_config.sh](https://github.com/srcc-msu/octotron/blob/master/scripts/react_config.sh) and [scripts/react_mail.sh](https://github.com/srcc-msu/octotron/blob/master/scripts/react_mail.sh) for example of a simple reaction.

Scripts and logfiles are not filenames directly - model uses a special keys for it. Keys are expanded to corresponding filenames in the [configuration file](Configuration-file#scripts-section).

##### method: Print

Chain method Print(string... attribute_name) adds more attributes to information, included to the response.

##### method: PrintParent

Chain method PrintParent(string... attribute_name) adds more parent attributes to information, included to the response. Parent is a single object, that has inbound link to the reacting object.

#### Example of a customized response
```python
Reaction(Danger("ems contact: fire detected. IMMEDIATE SHUTDOWN STARTED.", "type")
	.Exec("usr_shutdown_now")
	.Exec("usr_sms")
	.PrintPatent(type, ip, descr))
```

#### Example of UPS reactions
```python
ups_snmp_reactions = {
	Equals("ups_capacity_ok", False).Repeat(2) :
		(Critical("ups: capacity is low", "type", "ip", "capacity")
		, Recover("ups: capacity is ok", "type", "ip", "capacity")),

	Equals("battery_status_ok", False) :
		(Critical("ups: battery status changed", "type", "ip", "battery_status_ok")
		, Recover("ups: battery status is ok", "type", "ip", "battery_status_ok")),

	Equals("output_status", "onLine") :
		Recover("ups: status is ok", "type", "ip", "output_status"),

	Equals("output_status", "onBattery").Delay(10) :
		Critical("ups: power off, ups is on battery", "type", "ip", "output_status"),

	Equals("output_status", "switchedBypass").Repeatable(True) :
		Info("ups: bypass mode", "type", "ip", "output_status"),
}
```

#### Example of a logfile entry (json format)
```json
{ "time":1401115828, "event":"CRITICAL", "msg":"ups battery status changed", "this":{"AID":56,"type":"ups","ip":"192.168.1.23","battery_status":"lowBattery"}, "parent":{}}
```