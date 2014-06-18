The configuration file is described in Json format.

#### Configuration file layout description

Example of configuration:

    {
        "db":
        {
    		"name" : "sample",
    		"path" : "dbs/",
    	},

    	"graph" :
    	{
        	"object_index" : ["type", "node", "ip"],
        	"link_index" : ["type"]
    	},
    
        "logs" :
        {
            "all" : "log/all.log",
            "errors" : "log/errors.log"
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
        },

    	"http" :
    	{
    		"port" : 4448,

    		"request" : { "user" : "", "password" : "" },
    		"modify" : { "user" : "", "password" : "" },
    		"control" : { "user" : "", "password" : "" }
    	}
    }

#### `db` section
- db.name - prefix for all model files
- db.path - the folder where the model will be stored

#### `graph` section
- graph.object_index - list of objects properties, which will be added to the DB index. 
- graph.object_index - list of links properties, which will be added to the DB index. 

#### `http` section
- http.port - port where the http request processor will listen
- http.request.{user,password} - user and password for http access to request operations, may be empty
- http.modify.{user,password} - user and password for http access to modify operations, may be empty
- http.control.{user,password} - user and password for http access to control operations, may be empty

#### `logs` section
Logs section specifies how a log's 'key' translates to log's filename. Log keys are used in reactions - in model description you do not specify files directly, but use the keys for it.
`all` and `errors` are 2 predefined logs, that are used in predefined reactions. This keys may be removed and you may use additional log files in customized reactions.
All messages from the model will be written to the file, specified by the key `all`.
All messages with type `critical` or `danger` will be written to the file, specified by key `errors`.

#### `scripts` section
Scripts section specifies how a script's 'key' translates to scripts's filename. Scripts keys are used in reactions - in model description you do not specify files directly, but use the keys for it.

Some script's keys are reserved for some model events:
- script with key `on_start` will be executed when the model starts.
- script with key `on_finish` will be executed when the model stopped by a correct request.
- script with key `on_crash` will be executed when the model crashes due to an internal error. Error information will be stored on the disc and this script will be called with the error description file path as 1st parameter.

Scripts `on_critical`, `on_danger`, `on_warning`, `on_info`, `on_recover` will be used in default reactions for corresponding events. In the sample they all use the same script for mail notification. The script will be called with 5 parameters:

- $1 - timestamp
- $2 - event type (critical, danger, etc..)
- $3 - message
- $4 - object attributes
- $5 - parent attributes or empty string

The sample configuration contains some examples for reacting by sending a mail messages - see in [/scripts/](/srcc-msu/octotron/tree/master/scripts) directory.

