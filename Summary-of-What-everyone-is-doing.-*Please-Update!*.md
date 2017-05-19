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
- The camera mount was replaced by a sturdier printed version. The camera itself is now angled more appropiately to look at the 'road' ahead. Mounts were also printed and installed for three IR sensors. (One in the from and two at the back)
- The wheels were switched so that the two wheels powered by motors are now in the front and the third at the back. This will help communication between results received from images taken by the camera and the motorised wheels. Causing less room for error on the maze. The motors can now respond to what is directly above them
- a small lean due to the way the boards were stacked has been fixed (the problem was largely due to the ribbon cable between the pi and rabosheild)
- the bot now allows for the battery to be strapped to the bottom and not to the top. As the battery is heavy and fragile, it is much safer for it to be on the bottom and can be fastened and secured so it will not slide around and/or fall off and damage itself or the bot 


