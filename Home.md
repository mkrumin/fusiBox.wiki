# Welcome to the fusiBox wiki!
Here you ~~can~~ soon will be able to find information about what fusiBox is capable of and how to use it.

## Data acquisition
### Main fus GUI (Matlab GUI from Alan Urban and Gabriel Montaldo)
### Motor controller
### fusiListener (UDP client)
After starting the main fus GUI and the motor controller GUI run `fusiListener`. It will initialize a UDP client that will listen to UDP commands from `mpep/expServer` and act accordingly.
### Why do we need to use fusiWorkaround GUI?
Otherwise the acquisition is blocking the UDP communication.
### Acquiring a y-stack
* Start fus GUI and do all the necessary initial steps there
* Start motor controller
* Assign values to `animalName` and `yCoords` variables
* Run `acquireYStack_old()` with the necessary arguments
### Running an mpep-based experiment
### Running a signals-based experiment
***
## Data analysis
### YStack class
### Analysis of Kalatsky type experiments
### Stimulus triggered average response
### Visualization of raw data