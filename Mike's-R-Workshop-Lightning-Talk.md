I (Mike Messner) am using this page to describe the R project that I'll describe in our September workshop. This is a hobby (not EPA) project in which I write code to control my CNC machine.  

The machine (homemade) has three stepper motors. 
* One of them moves the router horizontally in the X direction. 
* A second one moves the carrier board (which carries the piece being carved) in the Y direction. 
* The third one moves vertically (Z axis).

The motors are identical and are set up to step in the same fashion, so when they move the same speed, they hum at the same pitch. What I've done is write some R code that moves the router so that the motors hum at selected pitches and for selected duration. 