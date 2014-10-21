Control operations provide administration information and control over the system.

#### Shutting down the system: `quit`

##### example
```c
/control/quit
```

#### Change system execution mode: `mode`
Currently there is only one mode - silent. In silent mode no reactions will be invoked.
- `silent` - turn on or off silent mode

##### example
```c
/control/mode?silent=true
/control/mode?silent=false
```

#### Print system snapshot: `snapshot`
Check all system reactions and print objects with errors.

##### example
```c
/control/snapshot
```

#### Print import statistics: `stat`
Show some statistics about import process - lengths of queues, number of requests for last minute and so on.

##### example
```c
/control/stat
```
