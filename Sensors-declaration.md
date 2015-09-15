Sensors must be created using one of helper function: `Long`, `Double`, `String`, `Boolean`.

Those functions take two parameters: `timeout` and `default_value`.

`timeout` describes what is a desired interval of sensor update interval. If the sensor is not updated in this interval - it will turn invalid. Interval is in seconds, use helper functions `Seconds`, `Minutes`, `Hours`, `Days` to set a desired interval.

`default_value` is used to set a specific initial value for the sensor. If not specified, special `undefined` value will be used.

Example:

```python
	"sensor" : {
		"integer_sensor" : Long(),
		"string_sensor" : String(Seconds(10)),
		"boolean_sensor" : Boolean(Minutes(40), true),
		"double_sensor" : Double(Days(1) + Hours(12), 1.0)
	}
```