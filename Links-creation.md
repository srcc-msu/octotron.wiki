Links represent any physical or logical links between objects. Links may have attributes attached to them and they will always have the attribute called `type`.

Links are declared by special connecting functions: `function(param1, param2, types)`
All functions connect two group of links by a special pattern, and generate links of the specified type. Params may be `OctoObject` or `OctoObjectList` - it depends on the function. All such functions are capable of producing many link with different types at once. There are two types of function: for creation directed and not directed links.

### Table of connecting functions

Return type | Function | Description
----|----|----
OctoLink | OneToOne/OneWithOne(OctoObject, OctoObject, links...) | Link from the 1st object to the 2nd object
OctoLinkList | EveryToOne/EveryWithOne(OctoObjectList, OctoObject, links...) | Links from all objects in the list to the single object
OctoLinkList | OneToEvery/OneWithEvery(OctoObject, OctoObjectList, links...) | Links from a single object to all objects in the list
OctoLinkList | EveryToEvery/EveryWithEvery(OctoObjectList, OctoObjectList, links...) | Links from Nth object in the 1st list to Nth object in the 2nd list, lists sizes must match
OctoLinkList | AllToAll/AllWithAll(OctoObjectList, OctoObjectList, links...) | Links from every object in the 1st list to every object in the 2nd list
OctoLinkList | EveryToChunks/EveryWithChunks(OctoObjectList, OctoObjectList, links...) | connect every object from the 1st list with chunks of `K` objects in the 2nd list, size of the 2nd list must be `K` times bigger than the size of the 1st list
OctoLinkList | ChunksToEvery/ChunksWithEvery(OctoObjectList, OctoObjectList, links...) | connect chunks of `K` objects from the 1st list with the corresponding object in the 2nd list, size of the 1st list must be `K` times bigger than the size of the 2nd list

#### Example of links creation

```python

chassis = CreateObject()

nodes = CreateObjects(count = N)
cpus = CreateObjects(count = N * 2)

# connect chassis with every node
OneToEvery(chassis, nodes, "contain") 

# connect every node with 2 cpus, create pair of links for each connection
EveryToChunks(nodes, cpus, ("contain", "power")
```