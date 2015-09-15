To describe a model you need to write a python script, which will generate and run a model. All model data may be stored in neo4j graph database, and will be loaded in consequent runs, IF the model description is unchanged.
Python is used instead of a custom configuration format - it is easy enough to understand without previous Python usage experience and also allows to do some complex generation, if you need it.

A typical model description should include next components:

- [objects creation and modular system](Objects-creation-and-modular-system)
- [attributes declaration](Attributes-declaration)
- [sensor declaration](Sensors-declaration)
- [rules declaration](Rules-declaration)
- [triggers declaration](Triggers-declaration)
- [reactions declaration](Reactions-declaration)
- [declaration of links between objects](Links-creation)

After you have finished a description of the model, see [model creation](Model-creation).