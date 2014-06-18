To describe a model you need to write a python script, which will generate a model and store it on the disk for a further usage.
Python is used instead of a custom configuration format - it is easy enough to understand without previous Python usage experience and also allows to do some complex generation, if you need it.
и
A typical model description should include next components:

- [attributes declaration](Declaring-attributes)
- [rules declaration](Declaring-rules)
- [reactions declaration](Declaring-reactions)
- [objects creation and assignment attributes, rules and reaction to them](Creating-objects)
- [declaration of links between objects](Creating-links)

After you have finished a description of the model, see [generating and starting a model](Generating-and-starting-a-model).