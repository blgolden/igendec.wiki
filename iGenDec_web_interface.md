# Running the iGenDec web interface
Once the [full installation of all three iGenDec components](Installation) is complete the web interface can be executed from the igendec project directory.  First change to the project directory (where you installed the web interface),
```
cd $GOPATH/igendec
```

In this folder is a small bash script called `runner` that can be used to start the web interface.  It issues the following command,
```
go run web.go -p 3000 -a localhost -u $HOME/tmp/igendecDB 2>&1 | tee log.$L
```
This will start a locally running instance of iGenDec that can be accessed by pointing your web browser to `localhost:3000`.  It will create the user space in the path specified by the -u argument.  This also provides output of actions to the screen and echoed to number log files with the prefix of 'log.'