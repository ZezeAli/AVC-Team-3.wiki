Hey I thought we could use this space to each post what we've been up to each week or every time we go in the lab or do any work on the AVC.

Please write what you've done, any problems and how you've solved it, anything you need from the other members etc.
Also include any photos, CAD and links to any code you are referencing.  Also any references from outside sources as well!

This will be a valuable source for our progress report and so we all can have an idea of what everyone is doing - GP



***







**Week 2 **

Mon 8th May - Sun 15th May

very abridged version 

Hardware:- GP
![](https://github.com/ZezeAli/AVC-Team-3/blob/d2c5ff7a39764e2cbd4510fb2569519b08da7df4/IMG_1792.JPG)

- Three Wheels, pi, rabosheild (with ADC), camera, IR sensors, 2x Motors (Left and Right Back Wheel)
- 'Hubcap' Motor bracket designed and printed by Ethan (CAD INCLUDED)  
- Needs sturdy camera mount and battery mount (3D printed). Currently has temp camera mount made with Popsicle sticks. 
- Will need a second IR sensor for Quad 4 - one in the front and one on the right as specified by Jacob (who has written similar code in the past)
- Might be too wide, considering turning hardware verticle
- Jacob added the red layer on top temporarily with the rubber bands to hold on to the battery while doing initial tests.

Software:
- An understanding of how the line following program was going to work was agreed upon between Armaan and Jacob during the meeting on Monday. We decided to use the technique talked about in lectures, and improve this technique later in the project if time permitted. 
- The line following code was written up Monday night and bug fixed and tested on Tuesday evening. It almost works but requires a bit more hands on testing and tweaking to get through the entire quadrant.

**Week 3:**

Hardware -GP
![](https://github.com/ZezeAli/AVC-Team-3/blob/Photos-and-Progress/IMG_1812.JPG)

Big changes were made to the bot this week
- The camera mount was replaced by a sturdier printed version. The camera itself is now angled more appropriately to look at the 'road' ahead. Mounts were also printed and installed for three IR sensors. (One in the from and two at the back)
- The camera mount is adjustable. It can move from left to right and the angle of the camera can be changed 
- The wheels were switched so that the two wheels powered by motors are now in the front and the third at the back. This will help communication between results received from images taken by the camera and the motorised wheels. Causing less room for error on the maze. The motors can now respond to what is directly above them
- a small lean due to the way the boards were stacked has been fixed (the problem was largely due to the ribbon cable between the pi and rabosheild)
- the bot now allows for the battery to be strapped to the bottom and not to the top. As the battery is heavy and fragile, it is much safer for it to be on the bottom and can be fastened and secured so it will not slide around and/or fall off and damage itself or the bot 

Software- Armaan

16/5/2017

The current version on the code means that is runs through very fast as we are only taking 64 pixels from the cross section , in order to slow the rate at which it runs we have decided to gather all 320 pixels from the cross section. In doing this we hope that it will increases the accuracy of the program reading from the white lines.  

Issues that we are finding;

Error Fixing:

//explain how we used the getpixel method before and after the error


We have found after running the program that pi does not recognise white pixels. After a very long time and running a few tests we found that the the camera was gaining white pixel readings that were less than 128 which meant that it read white but the pixel value was too low in order for the loop to run and the white counter to increment. In order to fix this rather than the pixel being > 128 reading white we changed it to be > 60. After testing we found that this still works efficiently reading white surfaces above this value and anything else below.
We also had the columns and rows the wrong was around in the getpixel method, the way we had it meant that we were reading from a vertical line rather than a horizontal line. 



18/05/17
Today we went through the code and worked on debugging the code that we have to make it actually follow the line of the maze. We encountered a few problems from the write up of out initial code. We found that the pi was not getting very off readings from what we expect causing the pi to not detect the while line. The error margin was very off always getting negative readings. 

We found that the problem was in our getPixel method call statement in which we were incrementing columns rather than rows causing us to get pixel readings from a vertical cross section rather the a horizontal one. Also our range was off, as we had forgotten to change it back from a testing value to take a scope of the full camera image. Tomorrow we will further debug the code hopefully making it follow the line.


