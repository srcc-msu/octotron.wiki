Links represent any physical or logical links between objects. Links may have attributes attached to them and they will always have the attribute called `type`.

Links are declared by special connecting functions: `function(param1, param2, types)`
All functions connect two group of links by a special pattern, and generate links of the specified type. Params may be `ModelObject` or `ModelObjectList` - it depends on the function. All such functions are capable of producing many link with different types at once. There are two types of function: for creation directed and not directed links.

### Table of connecting functions

Return type | Function | Description
----|----|----
OctoLink | OneToOne/OneWithOne(ModelObject, ModelObject, links...) | Link from the 1st object to the 2nd object
ModelLinkList | EveryToOne/EveryWithOne(ModelObjectList, ModelObject, links...) | Links from all objects in the list to the single object
ModelLinkList | OneToEvery/OneWithEvery(ModelObject, ModelObjectList, links...) | Links from a single object to all objects in the list
ModelLinkList | EveryToEvery/EveryWithEvery(ModelObjectList, ModelObjectList, links...) | Links from Nth object in the 1st list to Nth object in the 2nd list, lists sizes must match
ModelLinkList | AllToAll/AllWithAll(ModelObjectList, ModelObjectList, links...) | Links from every object in the 1st list to every object in the 2nd list
ModelLinkList | EveryToChunks/EveryWithChunks(ModelObjectList, ModelObjectList, links...) | connect every object from the 1st list with chunks of `K` objects in the 2nd list, size of the 2nd list must be `K` times bigger than the size of the 1st list
ModelLinkList | ChunksToEvery/ChunksWithEvery(ModelObjectList, ModelObjectList, links...) | connect chunks of `K` objects from the 1st list with the corresponding object in the 2nd list, size of the 1st list must be `K` times bigger than the size of the 2nd list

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