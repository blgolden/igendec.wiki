# THIS IS A VERY OLD AND STALE VERSION OF iGENDEC
<b>This version is not maintained and contains potential security flaws because of the use of old versions of libraries. Users are strongly discouraged from using this implementation.

The Beef Improvement Federation offers a modern and well-maintained version.  It includes enhanced features and also a Beef-on-Dairy implementation.  Users can access it at http://igendec.beefimprovement.org</b>

# iGenDec

iGenDec is web based software that calculates the marginal economic values (MEV) of a selection index suitable for making breeding stock purchase decisions in North American commercial beef cattle production systems. It uses a simulation model to estimate the second derivatives of the profit function (MEV) for a specific production situation. The user, supported by a trained facilitator, provides parameters that reflect a commercial cattle operation. iGenDec then provides a selection index that can be used to value alternative bull, semen, heifer or embryo purchases.

A complete web based installation of iGenDec requires three separate components - the web interface in the https://github.com/blgolden/igendec repository, and the model and starter programs in the https://github.com/blgolden/iGenDecModel repository.

## Installation

iGenDec is written in the [Go programming language](https://golang.org/). Installation instructions for iGenDec [can be found here](Installation). The iGenDec system has been tested only on Linux, but should work on OS X or Windows.

## Using the web interface
The web interface substantially simplifies the process of building an index.  However, constructing an economically optimal selection index requires some technical training to avoid simple mistakes. Therefore, the web interface assumes that the user will be a trained facilitator.
Matt Spangler is responsible for the facilitator training materials.  The reader is encouraged to contact Dr. Spangler for more information on operation of the web interface.  Information for launching the web interface [can be found here](iGenDec-web-interface). 

## Command line iGenDec
The original intent of iGenDec was to provide a web interface to trained facilitators for the construction of selection indexes for beef cattle.  Because the construction of selection indexes is a complex topic, it is not reasonable to expect a sensible selection index would result from a user who lacks training in the art.  However, the web interface makes only some tunable parameters for the underlying simulation model available to make changes. More experienced users may want to run iGenDec from the command line in a terminal emulator. Instructions for running iGenDec from the command line [can be found here](Running-from-command-line). This section also has a link to a discussion of the hjson files with tunable parameters.
