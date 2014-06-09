Objects can be created by two functions:

`CreateObject(attributes, rules, reactions)` returns a simple object (instance of `OctoObject`)
`CreateObjects(attributes, rules, reactions, count)` returns a list of object (instance of `OctoObjectList`)

Those functions create required object and set them specified attributes, rules and reactions. Parameter can be either or a single dictionary, or a list of required dictionaries.

####Example of object creation:

```python
upses = CreateObjects(
    [snmp_general_attributes, ups_snmp_attributes]
    , ups_snmp_rules
    , [ups_snmp_reaction, snmp_general_reactions]
    , UPS_COUNT)
```