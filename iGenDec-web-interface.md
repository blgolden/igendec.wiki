# Running the iGenDec web interface
Once the [full installation of all three iGenDec components](Installation) is complete the web interface can be executed from the igendec project directory.  First change to the project directory (where you installed the web interface),
```
cd $GOPATH/igendec
```

In this folder is a small bash script called `runner` that can be used to start the web interface.  It issues the following command,
```
go run web.go -p 3000 -a localhost -u $HOME/tmp/igendecDB 2>&1 | tee log.$L
```
This will start a locally running instance of iGenDec that can be accessed by pointing your web browser to `localhost:3000`.  It will create the user data storage space in the path specified by the -u argument.  This also provides output of actions to the screen and echoed to numbered log files with the prefix of 'log.'  The 'numbered' log files indicate if a crash occurred.  I.e., if the web interface crashes then a new, consecutive numbered log.? is created and continues logging.  Please look at the log files and if something doesn't make sense please contact blgolden57@gmail.com or mspangler2@unl.edu.

Be sure to use something like `nohup` or `screen` to keep the run persistent when you close the terminal window.

# web.go command line parameters
The following are parameters that can be passed from the command line to start the igendec web interface program, `web.go`.

## -a, --addr="localhost"        
Address to listen on.

## -d, --bull-database="./epds"
Path to the directory containing all of the epds for running jobs against.  This directory should contain one directory for each data set. The contents of the [directory is described here.](EPDs-directory)

## --eco-weaning-path="./defaultEcoWeaning.hjson"  
Path to the default economic index parameter file for weaning.  The [economic index files' parameters is described here.](Economic-index-hjson-parameters)

##      --eco-weaning-term-path="./defaultEcoWeaningTerm.hjson"  
Path to the default economic index parameter file for weaning for a terminal index.  The [economic index files' parameters is described here.](Economic-index-hjson-parameters)

##      --eco-background-path="./defaultEcoBackground.hjson"  
Path to the default economic index parameter file for weaning.  The [economic index files' parameters is described here.](Economic-index-hjson-parameters)

##      --eco-background-term-path="./defaultEcoBackgroundTerm.hjson"  
Path to the default economic index parameter file for weaning for a terminal index.  The [economic index files' parameters is described here.](Economic-index-hjson-parameters)

##      --eco-fat-path="./defaultEcoFatcattle.hjson"  
Path to the default economic index parameter file for fat cattle.  The [economic index files' parameters is described here.](Economic-index-hjson-parameters)

##      --eco-fat-term-path="./defaultEcoFatcattleTerm.hjson"  
Path to the default economic index parameter file for fat cattle for a terminal index.  The [economic index files' parameters is described here.](Economic-index-hjson-parameters)

##      --eco-slaughter-path="./defaultEcoSlaughtercattle.hjson"  
Path to the default economic index parameter file for slaughter cattle.  The [economic index files' parameters is described here.](Economic-index-hjson-parameters)

##      --eco-slaughter-term-path="./defaultEcoSlaughtercattleTerm.hjson"  
Path to the default economic index parameter file for slaughter cattle for a terminal index.  The [economic index files' parameters is described here.](Economic-index-hjson-parameters)

## --help                    
Show context-sensitive help (also try --help-long and --help-man).
      
## --master-path="./defaultMaster.hjson"  
Path to the default master parameter file

## -p, --port=3000               
Port to listen on.

## -b, --user-blacklist="./user-blacklist.txt"  
Path to file containing a list of names. These users will not be authenticated on login

##  -u, --users-path="/tmp/igendecDB"  
Path to location where users' accounts are stored

##      --version                 
Show application version.


