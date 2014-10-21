The configuration file is described in Json format.

Example of configuration:
```json
{
	"model" :
	{
		"name" : "sample",
		"path" : "sample_model",
		"main" : "sample.py"
	},

	"system" :
	{
		"path" : "",
		"log_dir" : "log/"
	},

	"db" :
	{
		"path" : "dbs/"
	},

	"graph" :
	{
		"object_index" : ["type", "node", "ip"],
		"link_index" : ["type", "source", "target"]
	},

	"http" :
	{
		"port" : 4448,

		"view" : { "user" : "", "password" : "" },
		"modify" : { "user" : "", "password" : "" },
		"control" : { "user" : "", "password" : "" }
	},

	"scripts" :
	{
		"on_start" : "scripts/octotron_start.sh",
		"on_finish" : "scripts/octotron_finish.sh",
		"on_crash" : "scripts/octotron_crash.sh",

		"on_critical" : "scripts/react_mail.sh",
		"on_danger" : "scripts/react_mail.sh",
		"on_warning" : "scripts/react_mail.sh",
		"on_info" : "scripts/react_mail.sh",
		"on_recover" : "scripts/react_mail.sh"
	}
}
```

#### `model` section
- model.name - model name
- model.path - path to the folder with all model files
- model.main - main python file of the project

#### `system` section
- system.path - path to the folder with octotron system, where octopy and octopy_lib is located
- system.log_dir - directory for log files

#### `graph` section
- graph.object_index - list of objects properties, which will be added to the DB index. 
- graph.object_index - list of links properties, which will be added to the DB index. 

#### `http` section
- http.port - port where the http request processor will listen
- http.request.{user,password} - user and password for http access to request operations, may be empty
- http.modify.{user,password} - user and password for http access to modify operations, may be empty
- http.control.{user,password} - user and password for http access to control operations, may be empty

#### `db` section
- db.path - the folder where the model neo4j graph will be stored

#### `scripts` section
Scripts section specifies how a script's 'key' translates to scripts's filename. Scripts keys are used in reactions - in model description you do not specify files directly, but use the keys for it.

Some script's keys are reserved for some model events:
- script with key `on_start` will be executed when the model starts.
- script with key `on_finish` will be executed when the model stopped by a correct `control/quit` request.
- script with key `on_crash` will be executed when the model crashes due to an internal error. Error information will be stored on the disc and this script will be called with the error description file path as 1st parameter.

Scripts `on_critical`, `on_danger`, `on_warning`, `on_info`, `on_recover` will be used in default reactions for corresponding events. In the sample they all use the same script for mail notification. The script will be called with next default parameters:

- $1 - event type (critical, danger, etc..)
- $2 - json message(same as in logs)
- $3.. - rest parameters will be used for user defined message


If the user provides a custom parameters to `Exec` function, the will be inserted in the beginning and default parameters will be shifted.

The sample configuration contains some examples for reacting by sending a mail messages - see in [/scripts/](/srcc-msu/octotron/tree/master/scripts) directory.

