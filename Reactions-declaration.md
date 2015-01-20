Reactions are described in corresponding section of module as python dictionary : the key is a match type: `Type(attribute_name, attribute_value)`, the value is the reaction.
`Type` may be one of `Equals`, `NotEquals` and `Invalid`. The reaction will be executed, when the `attribute_name` value equals/not equals to `attribute_value` or when attributes becomes invalid;

By default the response will be called only once, when the 'fail' occurs first time. Any consequent 'fails' will not cause the response. A single 'good' state will allow the response to be called again. 

`Good Fail Fail Fail Fail` - response will be called only once.

`Good Fail Fail Good Fail` - response will be called two times.

This behavior may be changed with `Repeatable(True)` modification (see below).

The reaction is declared as follows: `response_begin` or `(response_begin, response_end)`
- `response_begin` describes actions that will happen when reaction begins.
- `response_end` describes actions that will happen when reaction ends. Nothing will be called if it is missing.

The reaction condition may be modified by special conditions:
* Delay(N) - the response will be called, only when the condition persists for N or more seconds.
* Repeat(N) - the response will be called, only when the condition repeats N or more times.
* Repeatable(True|False) - the response will be called every time, when the 'fail' repeats, regardless if it is first time or not.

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
	Equals("ups_capacity_ok", False).Repeat(2) :
		( Critical("tag", "POWER")
			.Msg("msg", "ups({ip}): capacity is low")
		, Recover("tag", "POWER")
			.Msg("msg", "ups({ip}): capacity is ok", "type")),

	Equals("battery_status_ok", False) :
		(Critical("tag", "POWER")
			.Msg("msg", "ups({ip}): battery status changed: {battery_status_ok})
		, Recover("tag", "POWER")
			.Msg("msg", "ups({ip}): battery status is ok: {battery_status_ok}))
}
```

#### Example of a logfile entry (json format)

```json
{
    "info": {
        "status": "WARNING",
        "time": 1413807437
    },
    "model": {
        "attribute": {
            "AID": 82816,
            "name": "reallocated_sector_ct_ok",
            "value": false
        },
        "entity": {
            "const": {
                "AID": 82800,
                "_static_disk_temp_max": 40,
                "type": "disk"
            },
            "sensor": {
                "current_pending_sector": 0,
                "hardware_ecc_recovered": 1635334,
                "offline_uncorrectable": 0,
                "reallocated_sector_ct": 590,
                "reported_uncorrect": 0,
                "seek_error_rate": 0,
                "spin_retry_count": 0,
                "temperature_celsius": 23,
                "udma_crc_error_count": 0
            },
            "var": {
                "current_pending_sector_ok": true,
                "offline_uncorrectable_ok": true,
                "reallocated_sector_ct_ok": false,
                "reported_uncorrect_ok": true,
                "spin_retry_count_ok": true,
                "temp_ok": true,
                "udma_crc_error_count_ok": true
            }
        },
        "reaction": {
            "AID": 82823,
            "repeated": 1,
            "template AID": 9
        }
    },
    "surround": [],
    "usr": {
        "descr": "reallocated_sector_ct growing",
        "loc": "node-37-09",
        "msg": "disk on node-37-09 reallocated_sector_ct growing : 590",
        "tag": "DISK"
    }
}
```