# iGenDec from the command line
Running iGenDec from the command line should only be performed by trained specialists in animal breeding or advanced students under close supervision.  Inexperienced users would likely create indexes that are not [economically optimal](http://guidelines.beefimprovement.org/index.php/Selection_Index).  However,an animal breeder that understands the mathematics of selection index theory and is experienced with the conditions found on North American beef cattle commercial operations may find it useful to run iGenDec from the command line in a terminal emulator (e.g., xterm in Linux).  This section and its links describe how to access the command line capabilities of iGenDec and the [tunable parameters in the hjson files](Parameters).  Before proceeding you should perform **all** the steps in the [installation instructions](Installation). 

## Organization
There are two separate programs used to generate the marginal economic values. The first program is the production system simulation model, that has an executable image name of `iGenDec`.  The second program is a wrapper program that will run the production system simulation many times with different random number seeds and produce the marginal economic values for an economically optimal index.  It is called `starter`. 

## Parameters
The `iGenDec` model is parameterized using two different [human readable json (hjson)](https://hjson.github.io/) files.  One file is used to describe the cattle and production environment. The other parameter file controls the specific information about the economic conditions of the target cattle operation.

### General Model Parameters
The general model parameters hjson file is specified using the -genParm=<filename.hjson> argument to the iGenDec model call.  The iGenDec web interface does not allow the user to access this file and make changes to it.  It is possible for the technical user to manipulate the values of this file by editing it from the Linux shell command line and executing iGenDec from the command line.  The parameters are explained in the [[Master hjson file parameters]] article.

### Economic index parameters
iGenDec's primary use is for producing marginal economic values useful for a selection index.

### Command Line Execution
<div name="command"></div>
The command line iGenDec model accepts the following parameters:

* -genParm=[hjson marameterization file]
* -outputMode='verbose' (default) or 'model'
* -seed=[int64 value]
* -bump [string,string,float]

#### genParm
Points to the [hjson file that contains the configuration parameters](Master-hjson-file-parameters) for the run. 

#### outputMode
Controls how the output from an execution is displayed.  For debugging and testing the default 'verbose' mode provides human-readable real time output. 

if `-outputMode=model` is provided then the output is information that is captured by the `starter` program. Otherwise `-output=verbose` (default) provides a substantial amount of information about the current run.

#### seed
Int64 random number generator seed for this run.

#### bump
Name of the genetic component to bump the bulls' breeding values by the supplied unit after burnin.  This is optional and no increase is performed if omitted. For example, `-bump=WW,D,1.` means to increase the bull's breeding value by 1lb after a burn in period.

