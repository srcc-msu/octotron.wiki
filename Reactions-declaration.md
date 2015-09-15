Reactions are described in corresponding section of module as python dictionary : the key is a reaction name, the value is the reaction object.

Reaction object has set of properties, that must be set to configure the reaction.

Example of reaction description:

```python
	"react" : {
		"notify_temperature" : Reaction()
			.On("bad_temperature")
			.Off("disable_all")
			.Begin(Danger("tag", "TEMPERATURE")
				.Msg("msg", "very high cpu temperature: {temperature}"))
			.End(Recover("tag", "TEMPERATURE")
				.Msg("msg", "temperature is back to normal: {temperature}"))
			.Repeatable()
	}
```

* On(trigger name[, repeat_delay][, time_delay]) - required triggers. Optional parameters can be used to specify how many times triggers must be triggered or how many seconds it must remain activated to begin the response.
* Off(trigger name) - prohibited triggers
* Begin(response) - starting reaction
* End(response) - finishing reaction
* Repeatable() - reaction is repeatable

The reaction will be executed, when all triggers, specified with `On` property are triggered and all triggers, specified with `Off` property are not triggered.

By default the response will be called only once, when the a 'fail' occurs first time. Any consequent 'fails' will not cause the response. A single 'good' state will allow the response to be called again. 

`Good Fail Fail Fail Fail` - response will be called only once.

`Good Fail Fail Good Fail` - response will be called two times.

This behavior may be changed by specifying `Repeatable()` property (see below).

There are 5 predefined classes of responses:
- Info
- Warning
- Danger
- Critical
- Recover

Each class has a predefined set of actions, that will be executed, but it can be extended with custom user actions for each response.

#### Customizing a response

Each response is described as follows: `Response(tag, message)`

The response `message` with the `tag` will be included in user-defined description of the error.

Responses are customized by applying chain methods to predefined templates. Each chain method generates a new response, accumulating all previous methods, and does not modify the existing response.

If you want to include value of some attribute to description, you can add the attribute name like this: `"value: {attribute_name}"` and it will be replaced in the runtime.

By default the system searches attributes on the same entity, where the reaction occurs. To extend this behavior you can add the relative path to another entity, following rules of [graph query format](Graph-query-format). For example, to print the IP address of a neighbor with ingoing link: `"IP address: {in_n.uniq:ip}"`.
The same method can be used for passing attributes values in parameters to the `Exec` script.

##### method: Msg
Chain method `Msg(tag, message)` adds another message to user defined section.

##### method: Exec

Chain method `Exec(String script_key, String... params)` executes a `script_key` script, it will get the specified `params` and default parameters from the system, see [this section](https://github.com/srcc-msu/octotron/wiki/Configuration-file#scripts-section).

See [scripts/react_config.sh](https://github.com/srcc-msu/octotron/blob/master/scripts/react_config.sh) and [scripts/react_mail.sh](https://github.com/srcc-msu/octotron/blob/master/scripts/react_mail.sh) for example of a simple reaction.

#### Example of a customized response
```python
Danger("tag", "ENVIRONMENT")
	.Msg("msg", "ems contact: fire detected. IMMEDIATE SHUTDOWN STARTED")
	.Exec("usr_shutdown_now")
	.Exec("usr_sms")
```

#### Example of UPS reactions
```python
ups_snmp_reactions = {
	"notify_ups_bad_capacity" : Reaction()
		.On("ups_bad_capacity", 2, 0)
		.Begin(Critical("tag", "POWER")
			.Msg("msg", "ups({ip}): capacity is low"))
		.End(Recover("tag", "POWER")
			.Msg("msg", "ups({ip}): capacity is ok", "type")),

	"notify_battery_status" : Reaction()
		.On("battery_status_changed")
		.Begin(Critical("tag", "POWER")
			.Msg("msg", "ups({ip}): battery status changed: {battery_status}))
		.End(Recover("tag", "POWER")
			.Msg("msg", "ups({ip}): battery status is ok: {battery_status}))
}
```