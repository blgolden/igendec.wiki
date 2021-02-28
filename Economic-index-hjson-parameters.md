Parameters for an economic index are configured in a separate hjson file from the parameters found in the [master hjson parameter file](Master-hjson-file-parameters).  This is because each type of index has parameters that are unique to that index, whereas the master parameters are used in every index.  The index parameter file is passed as to iGenDec using the `-indexParm=(hjson file name)` argument.  Examples of these hjson files can be found in the location where the iGenDec web interface was cloned into - e.g., 

```ls $GOPATH/igendec/defaultEco*.```

#### TOC:
- [Sale endpoints](#sale-endpoints)
- [Terminal versus generate replacements](#terminal-versus-generate-replacements)
- [Index components](#index-components)
- [Sale prices](#sale-prices)
- [Priced on a grid](#priced-on-a-grid)
- [Proportion of calves in a special program](#proportion-of-calves-in-a-special-program)
- [Feedlot feed cost](#feedlot-feed-cost)
- [Number of days backgrounded](#number-of-days-backgrounded)
- [Number of days on feed](#number-of-days-on-feed)
- [Pasture AUM cost for the cow-calf operation](#pasture-aum-cost-for-the-cow-calf-operation)
- [Monthly backgrounding cost](#monthly-backgrounding-cost)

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

## Index components
The genetic components of a selection is are specified by the `indexComponents:[(list)]` key.  An example index for calves sold at weaning and replacement heifers are retained is,

```        // Traits in the index
        indexComponents: [
                WW, D
                WW, M
                MW, D
                STAY, D
                CD, D
                CD, M
                HP, D
        ]
```
The list of values is the trait and genetic component of that trait where "D" indicates it is the additive direct genetic component and "M" indicates it is the maternal component of that trait.  Please one trait component per line with the D or M separated from the trait designation by a comma.  The trait designation key values' definitions can be found [in the this table](Master-hjson-file-parameters#Traits).   They are case sensitive.

It is important that care is taken in what components are included in order to develop an economically optimal selection index. Include only components for which an EPD is available in the data to which the index is to be applied.

## Sale prices
Cattle are generally priced at different values depending on their weight and potentially their sex.  Different weight, sex, and age at sale prices are specified using the `traitSexPricePerCwt:[(list)]` key.  Each row of the list designates a particular sale endpoint, sex, weight range and prices separated by a comma. An example for calves sold at weaning ("WW") would be,

```
        // Prices of sales
        traitSexPricePerCwt: [
WW,S,0,400,185
WW,S,400,500,185
WW,S,500,600,188
WW,S,600,700,168
WW,S,700,800,160
WW,S,800,9999,160
WW,F,0,400,178
WW,F,400,500,178
WW,F,500,600,165
WW,F,600,700,135
WW,F,700,9999,135
MW,C,0,9999,60
        ]
```
The first line after the "[" indicates a weaning sale endpoint ("WW") for a steer calf ("S"), between 0 and 400 lbs is valued at $185.00/cwt (hundred weight). 

The three possible sex codes are S for steer, F for heifer, and C for cow.  This table show the valid values for type of product designated in the first field,

| Value | Description of product sold |
| --- | --- |
| WW | Weaned calf |
| BG | Sold after being back grounded |
| FC | Sold after being fed in a feedlot, ready for harvest |
| SC | Sold as a carcass |
| MW | Cull cow |

For SC this would be the base price by carcass weight, including any over or under weight discounts.  Additional premiums or discounts are specified with the `gridPremiums:` key.

## Priced on a grid
For cattle sold as carcass, the SC values for sale price designation, pricing grid premiums and discounts can be applied using the `gridPremiums:[(list)]` key. For example,

```        
        // Grid premiums and discounts
        // Quality grades down, yield grades 1-5 across
        gridPremiums: [
           Prime,8.00,7.00,6.00,-9.00,-14.00
           Program,3.00,2.00,1.00,0.0,0.0
           Choice,2.00,1.00,0.00,-15.00,-20.00
           Select,-7.00,-8.00,-9.00,-24.00,-29.00
           Standard,-16.00,-17.00,-18.00,-33.00,-38.00
        ]
```
The first field in each row is the quality grade and the next five fields are the premiums and discounts corresponding to the yield grades 1 thru 5.  

The optional "Program" key in the first field indicates a premium for any cattle qualified for a special program such as CHB or CAB, etc.  The model assumes that to qualify the carcass must be choice or prime and yield grade three or lower.  

## Proportion of calves in a special program
The `proportionInProgram:(value)` key:value pair specifies what proportion of the operation's calves typically (historically) qualify for a special program (e.g., CHB, CAB, etc.).  This value ranges from 0 to 1.  If no program is considered in the pricing set this value to zero.

## Feedlot feed cost
The `feedlotFeedCost:(value)` key:value pair specifies the average cost of feed in $ per pound of dry matter.  This key is used only in indexes where the `saleEndpoint:` key is `slaughtercattle` or `fatcattle`.  For those two types of indexes it must be specified.

## Number of days backgrounded
The `backgroundDays:(value)` key:value specifies the number of days the calves will be backgrounded.  This key:value pair must be specified for indexes where the `saleEndpoint:` key is `backgroundedcattle`, `slaughtercattle` or `fatcattle`.  It can be set to 0 for `slaughtercattle and `fatcattle`

## Number of days on feed
The `daysOnFeed:(value)` key:value pair specifies the typical number of days on feed the calves will be fed. his key is used only in indexes where the `saleEndpoint:` key is `slaughtercattle` or `fatcattle`.  For those two types of indexes it must be specified.

## Pasture AUM cost for the cow-calf operation
The `aumCost:[(list)]` key specifies the cost for one animal unit month.  An AUM is the expected carrying cost for a 1000lb dry cow for the month.  There must be 12 values, one for each month with the first value for the month of January.

## Monthly backgrounding cost
The `backgroundAumCost:[(list)] is the monthly cost for a backgrounded animal that weights 1000lbs.  There are 12 values with the first value for January.

