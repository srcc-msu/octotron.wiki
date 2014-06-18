To create and run a model you must provide a runtime configuration file - it contains a database configuration, http request handler configuration and information about logging/used scripts.
See [configuration file](Configuration-file) for details.

#### Creation procedure

To create a model, run jython(*not* a standard python) on your main model file, providing the path to octotron.jar and configuration file as a parameter.

`jython -J-cp lib/octotron.jar sample_src/sample.py sample_src/config.json`

##### Creating a model with Makefile
Repace next variables in `Makefile.config`:

- MODEL_FILE - path to the main model file
- MODEL_CFG - path to the configuration file

Run `make model`

#### Start procedure
`java -Dsun.net.httpserver.nodelay=true -cp lib/octotron.jar ru.parallel.octotron.exec.StartOctotron sample_src/config.json`

The command calls the start procedure `ru.parallel.octotron.exec.StartOctotron` from main jar and passes the json configuration file.
It requires a param `-Dsun.net.httpserver.nodelay=true` to prevent the http component from slowing down (thank creators for inability to do it inside..)

##### Start procedure with a Makefile

`make run`

#### Test if it works

1) Copy above commands to create sample database or run command: `make model run`

2) Go to http://127.0.0.1:4448/control/selftest in your browser.
