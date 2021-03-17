# iGenDec from the command line
Running iGenDec from the command line should only be performed by trained specialists in animal breeding or advanced students under close supervision.  Inexperienced users would likely create indexes that are not [economically optimal](http://guidelines.beefimprovement.org/index.php/Selection_Index).  However,an animal breeder that understands the mathematics of selection index theory and is experienced with the conditions found on North American beef cattle commercial operations may find it useful to run iGenDec from the command line in a terminal emulator (e.g., xterm in Linux).  This section and its links describe how to access the command line capabilities of iGenDec and the [tunable parameters in the hjson files](Parameters).  Before proceeding you should perform **all** the steps in the [installation instructions](Installation). 

## Organization
There are two separate programs used to generate the marginal economic values. The first program is the production system simulation model, that has an executable image name of `iGenDec`.  The second program is a wrapper program that will run the production system simulation many times with different random number seeds and produce the marginal economic values for an economically optimal index.  It is called `starter`. 

## Parameters
The `iGenDec` model is parameterized using two different [human readable json (hjson)](https://hjson.github.io/) files.  One file is used to describe the cattle and production environment. The other parameter file controls the specific information about the economic conditions of the target cattle operation.

### General Model Parameters
The general model parameters hjson file is specified using the -genParm=<filename.hjson> argument to the iGenDec model call.  The iGenDec web interface does not allow the user to access this file and make changes to it.  It is possible for the technical user to manipulate the values of this file by editing it from the Linux shell command line and executing iGenDec from the command line.  The parameters are explained in the [[Master hjson file parameters]] article.

### Economic index parameters
iGenDec's primary use is for producing marginal economic values useful for a selection index.  These marginal economic values are estimated by performing repeated runs of the simulation model for each component in a selection index.  At each component, the genetic merit of the bulls used are bumped by one unit.  The MEV are then computed by taking the average of multiple runs at each bump and subtracting it from the average of multiple runs with no bump.  This difference is then multiplied by 2.0 to make them applicable to EPDs of potential breeding stock (i.e., bulls, semen, heifers, and embryos).  iGendec supports four different potential sale endpoints of the resulting progeny:
* weaning
* back grounders
* fed cattle
* one the rail grade and yield grid with an optional program premium (e.g., CHB, CAB, etc.)

Additionally, each endpoint can be analyzed with either a "terminal" index (all calves are sold, no replacement females are kept), or where females are kept as replacements for cull cows.

The parameters for these indexes are explained in the [economic index hjson parameter file](Economic-index-hjson-parameters) which is the value given to the `-indexParm (filename.hjson)` argument.


### Command Line Execution
<div name="command"></div>
The command line iGenDec model accepts the following parameters:

* -genParm=[hjson parameter file] (required)
* -indexParm=[hjson parameter file] (required)
* -outputMode='verbose' (default) or 'model' (optional)
* -seed=[int64 value] (optional)
* -bump [string,string,float] (optional)

#### genParm
Points to the [hjson file that contains the configuration parameters](Master-hjson-file-parameters) for the run. 

#### indexParm 
Points to the [hjson file that contains the parameters for the selection index being constructed](economic-index-hjson-parameters)

#### outputMode
Controls how the output from an execution is displayed.  For debugging and testing the default 'verbose' mode provides human-readable real time output. 

if `-outputMode=model` is provided then the output is information that is captured by the `starter` program. Otherwise `-output=verbose` (default) provides a substantial amount of information about the current run.

#### seed
Int64 random number generator seed for this run.

#### bump
Name of the genetic component to bump the bulls' breeding values by the supplied unit after burnin.  This is optional and no increase is performed if omitted. For example, `-bump=WW,D,1.` means to increase the bull's breeding value by 1lb after a burn in period.

