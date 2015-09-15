Triggers are like [rules](Rules-declaration), but they may use only rules, that return boolean values.

Triggers are used to indicate some situation, when reactions is needed.

Example of rule trigger declaration:

```python
	"trigger" :
	{
		"bad_temperature" : GTArg("temperature", "temperature_max"),
		"disable_all" : Manual()
	},
```

Triggers may use a special `Manual` rule, that always returns `false`. Such triggers may be activated only manually via http request.