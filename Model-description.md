To describe a model you need to write a python script, which will generate a model and store it on the disk for a further usage.
Python is used instead of a custom configuration format - it is easy enough to understand without previous Python usage experience and also allows to do some complex generation, if you need it.

A typical model description should include next components:

- [attributes declaration](Attributes-declaration)
- [rules declaration](Rules-declaration)
- [reactions declaration](Reactions-declaration)
- [objects creation and assignment attributes, rules and reaction to them](Objects-creation)
- [declaration of links between objects](Links-creation)

After you have finished a description of the model, see [model creation](Model-creation).