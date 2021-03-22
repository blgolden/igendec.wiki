# Installation

A complete web based installation requires the installation of three components.  While this may seem excessively complex, the go programming language makes it very easy.  But before you can install iGenDec you must have the go language installed with at least version 1.16. To determine what version you have or if go is not installed enter:
```
go version
```
If this comes back saying you do not have go lang installed then please see https://golang.org/doc/install
## The model
The first of the three programs to build and install is the simulation model.  You can clone it from github.com by opening up your favorite terminal emulator (e.g., xterm, etc.) and changing to your $GOPATH,
```
cd $GOPATH
```
and retrieving a clone of the repository using git,
```
git clone https://github.com/blgolden/iGenDecModel.git
```
Of course, be sure you have git installed.  I'll leave that to you since you are already on github.com if you're reading this.

## The simulation model
Once the clone is finished,
```
cd iGenDecModel/iGenDec
```
This is where the source code for the simulation model resides.

First, make an executable image of the iGenDec model by running,
```
go build
```
This will build the iGenDec executable.  You should then move this to someplace in your $PATH variable.  For example if you are on linux and have a bin directory in your home directory that appears in your $PATH you should,
```
mv iGenDec ~/bin
```
You should be able to type `iGenDec` and press enter to see the use message,
```
$ iGenDec

	*** iGenDec ver alpha0.1.7a ***

Error: A parameter file name must be provided on the command line
	iGenDec -genParm=[file name]

Usage of ./iGenDec:
  -genParm string
    	The iGenDec parameter file (required)
  -indexParm string
	The index setup hjson file (optional)
  -outputMode string
    	'verbose'(default) or 'model' (default "verbose")
  -seed int
    	Random number generator seed (int64) (default 1234)
  -user string
    	user=[Username] (default "admin")
  -bump string,string,float
	Name of the genetic component to bump the bulls 1 unit after burnin - e.g. WW,D,1.

2021/02/24 15:59:50 no parameter file name provided
```

## Starter program
The starter program is used to run the model multiple times with different random number seed values and bumping the breeding value of bulls for the traits in an index by 1 unit one trait at a time.  It then aggregates the results for the repeated runs and calculates the marginal economic values (MEV).

The starter program's source code was installed with the clone of the iGenDecModel repository.  First change to the starter program's source tree,
```
cd $GOPATH/iGenDecModel/starter
```
Then build the starter program's executable image,
```
go build
```
Then move the executable image to a place in your $PATH, preferably the same location you moved iGenDec to. E.g.,
```
mv starter ~/bin
```

The parameters for starter program's parameters are:
```
$ starter

Usage of ./starter:
  -genParm string
        The iGenDec parameter file (required)
  -indexParm string
        The index setup hjson file (optional)
  -outputMode string
        'verbose' or 'table' or 'web' (default "verbose")
  -seed int
        Random number generator seed (int64) (default 1234)
  -user string
        user=[Username] (default "admin")
  -nSamples int
        Number of samples per bump (default 100)
  -outputFile string
        Optional hjson file of MEV
  -version
        Print the version number and exit
  -database-path string
    Path to the top level directory where the EPD data are stored
```
## Web interface 
Running iGenDec from the command line provides access to many more parameters then the web interface.  However, the web interface is very easy to use.  Only experts in animal breeding should consider running iGenDec from the command line.  To install the web interface change to your $GOPATH,
```
cd $GOPATH
```
Then clone the repository,
```
git clone https://github.com/blgolden/igendec.git
```
Once cloned, it is ready to run. [Go here for instructions for running the web interface](iGenDec-web-interface).  Experts in the art may want to access more complete technical features of iGenDec by [running it from the command line](Running-from-command-line).

