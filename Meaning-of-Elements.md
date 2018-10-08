![reference](https://suchmememanyskill.github.io/icons/reference.png)

The image above is a layout i made, we're gonna use this as an example on where the ui elements are located

### Green - N_MyPage
Your profiles will be listed here, In the format L_BtnAccount_00 (and so on). Modifying the X and Y values here will move this bit of the ui

### LightBlue - L_Hud
Controls the position of the clock, connectivity and battery icons

### Yellow - L_BalloonCtrl
Controls the position of the currently selected controller

### Blue - N_System
Controls the position of the system buttons independently

### Red - Game icons
Inside N_Gameroot > N_Game, You'll see a whole bunch of elements. You can move these individually, meaning you can get a layout like mine. The red numbers correspond with how i layed out my N_Icon's

## Additional Info
N_ScrollArea - This should be located in the center of the screen. The size of this element **matters**. This element controls where you can tap on the screen, so make sure to size it correctly!

N_Scrollwindow - The bane of my existance. This controls where the switch can scroll. Setting the X value of the size too low causes the left side of the screen to become unreachable, setting the X value of the size too high causes a weird warping bug (aka moonlaunch). Try setting the x value of the size to 740. If this doesn't fix it, try bruteforcing it until you get it.
 