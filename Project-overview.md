### Overview

Octotron is a modeling system for controlling and monitoring complex systems - supercomputers, networks and so on.
The model is described and operated as directed graph with attributes, rules and reactions on nodes and edges.

Nodes represent any real and logical object in the model, such as computing nodes, switches, pdu, etc.

Attributes represent system characteristics obtained from the monitoring environment, provided by user or calculated by rules. Example - cpu user load, temperature, free space, etc.

Rules allow to construct complex attributes, depending on one or more simple attributes. A rule can be used to calculate a speed of simple attribute or to check if the value above or below the specified threshold.
Example - using a rule to turn attribute "cpu_temperature_ok" to false, when the "temperature" is above 80C.

Reaction is a set of action that will be invoked when an attribute becomes a certain value. Example - send a mail, when attribute "cpu_temperature_ok" on the node "cpu" becomes false or write message to a logfile, when S.M.A.R.T error occur.

### See also
- [Describing a model](Describing-a-model)
- [Generating and starting a model](Generating-and-starting-a-model)
- [Operating a model](Operating-a-model)

The repository contains a small sample model, that can be used to explore and test the system.
Clone the repository and run the model. 
visit http://127.0.0.1:4448/modify/import?path=obj(ip==10.0.0.1).out_n().q(lid==0)&name=temperature&value=99 in your browser - the entry `very high cpu temperature` must appear in the log file in `log` directory.