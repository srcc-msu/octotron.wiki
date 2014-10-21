Graph query has a following syntax: `operation1(params...).operation2(params...).operation3(params...)`
If the `params...` list is empty - parenthesizes may be omitted, ie (operation1.operation2.operation(params...)`

Every graph query must start with a request to indexed attribute(indexed attributes are specified in [configuration file](Configuration-file)). Following operations modify a result of previous operations, allowing you to form a result you want.

For example, if you need to get all objects, representing disks on nodes of a single chassis(with `number` 3), you may use next query:
`obj(type==chassis).q(number==3).out_n(type==contain).q(type==node).out_n(type==contain).q(type==disk)`

#### Table of all graph query operations

|operation|parameters|description|
|---|---|---|
|obj|`name`|query objects from the index, can query all objects that have attribute `name`|list of objects|
|obj|`name=value`|query objects from the index, can query all objects that have attribute `name` = `value`|list of objects|
|link|`name`|query links from the index, can query all links that have attribute `name`|list of links|
|link|`name=value`|query links from the index, can query all links that have attribute `name` = `value`|list of links|
|q|`name`|filter the current list to keep only objects, that have a `name` attribute|
|q|`name=value`|filter the current list to keep only objects, that have a `name` attribute with value `value`|
|uniq|no params|removes duplicates from the result of previous operation|
|in_n|no params|get all neighbors that has incoming links to current objects|
|in_n|`name`|get all neighbors that has incoming links to current objects and such links have attribute `name`|
|in_n|`name=value`|get all neighbors that has incoming links to current objects and such links have attribute `name`=`value`|
|out_n|no params|get all neighbors that has outgoing links to current objects|
|out_n|`name`|get all neighbors that has outgoing link to current objects and such links have attribute `name`|
|out_n|`name=value`|get all neighbors that has outgoing links to current objects and such links have attribute `name`=`value`|
|all_n|no params|get all neighbors that has any link to current objects|
|all_n|`name`|get all neighbors that has any link to current objects and link such links have attribute `name`|
|all_n|`name=value`|get all neighbors that has any link to current objects and link such links have attribute `name`=`value`|
|in_l|no params|get all incoming links for the current list of objects|
|out_l|no params|get all outgoing links for the current list of objects|
|all_l|no params|get all links for the current list of objects|
|source|no params|get all object that are source for the current list of links|
|target|no params|get all object that are target for the current list of links|

#### Example of queries:
```c
# get ems sensor on ems system with ip 192.168.1.1
obj(ip==192.168.1.1).out_n(type==include).q(type==ems_sensor).q(id==0)

# get batch queue regular
obj(type==queue).q(queue_name==regular)

# get interface eth0 for node node-34-01
obj(node==node-34-01).out_n(type==contain).q(descr==eth0) 

# get all chassis, that has overheating cpus
obj(type==node).out_n(type==contain).q(type==cpu).q(temp_ok==false).in_n.in_n.uniq
```
