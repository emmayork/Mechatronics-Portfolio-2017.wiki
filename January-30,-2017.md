Date: January 30, 2017

Objective: Look into making slanted sliders for PlateMover UI.

Progress Today: At the start of the day, we had slanted sliders that appeared on the UI but did not actually cause the hardware to move. We studied the the bar slider library to see how it was different from our code, and after playing around with it and making a few changes, the sliders worked.    
    
![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/Screen%20Shot%202017-02-14%20at%2011.44.02%20PM.png)   
   
Setbacks / Challenges / Iterations: There was a section of code in the slanted slider library that looked like touch settings, but it was very poorly commented. We tried many combinations of making the different lines "true", "false", or "null" until we got the sliders to smoothly move. Another problem was that the sliders for plates 1 and 4 are horizontal, but for the sake of keeping everything unified, we decided to use our angled slider code for those two as well, just making the angle so minimal that it looked horizontal. However, there must be some issue with this strategy, because those two aren't working like that. We're going to have to sacrifice the unity and just make them regular bar sliders.

Next Day Action Plan: Fix sliders for plates 1 and 4.

Photos:    
![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/Screen%20Shot%202017-02-14%20at%2011.33.31%20PM.png)    
Sliders on the PlateMover UI.