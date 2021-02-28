Parameters for an economic index are configured in a separate hjson file from the parameters found in the [master hjson parameter file](Master-hjson-file-parameters).  This is because each type of index has parameters that are unique to that index, whereas the master parameters are used in every index.  The index parameter file is passed as to iGenDec using the `-indexParm=(hjson file name)` argument.  Examples of these hjson files can be found in the location where the iGenDec web interface was cloned into - e.g., 

```ls $GOPATH/igendec/defaultEco*.```

## Sale endpoints 
Indexes can be built for four different calf sale endpoints that are used by commercial cow-calf operations.  The sale endpoint for an endpoint is specified by the `saleEndpoint:(value)` key:value pair.  The `value` can be one of the four values in the following table,

| Value | Description |
| --- | --- |
| `weaning` | Calves are sold at weaning |
| `background` | Calves are sold post weaning after a specified number of days being backgrounded |
| `fatcattle` | Calves are are sold after being fed in a feedlot and, optionally, backgrounded |
| `slaughtercattle` | Calves are sold on the rail and valued using grade and yield with an optional program premium (e.g., CHB, CAB, etc.) | 

## Terminal versus generate replacements
The `indexTerminal:(boolean)` key:value pair specifies if the index is a "terminal" index for each of the sale endpoints specified by the `saleEndpoint:(value)` key:value pair. If set as,
```terminalIndex:true```
then all calves are sold, no heifer calves are retained to replace cull cows.  Also, no burn in of the simulation is performed so the distribution of cow ages is controlled entirely by the `ageDist:[list]` key in the [master hjson file](Master-hjson-file-parameters#ageDist)



