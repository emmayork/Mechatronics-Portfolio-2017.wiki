Date: January 30, 2017

Objective: Reassemble hardware, look into making slanted sliders for PlateMover UI.

Progress Today: At the start of the day, we had slanted sliders that appeared on the UI but did not actually cause the hardware to move. We studied the the bar slider library to see how it was different from our code, and after playing around with it and making a few changes, the sliders worked.

```cpp
 var angledSliderSize = windowWidth*0.1;
  this.angledSliderPlate2 = new AngledSlider(
                  windowWidth*0.1, // x1 position
                  windowHeight*0.1, // y1 position
                  windowWidth*0.5, // x2 position
                  windowHeight*0.5, // y2 position
                  0, //min
                  308, //max
                  0, //def4
                  angledSliderSize, //size    
                  this.dynamicChangePosition2.bind(this),// action to call on slider change
                  .4,//percentage
                  null); //drawText
  this.angledSliderPlate2.sliderImage(sliderLogo); // "sliderImage" sets the image of the knob of the slider object
  this.addActor(this.angledSliderPlate2); // adds slider to scene)
```
Setbacks / Challenges / Iterations: There was a section of code in the slanted slider library that looked like touch settings, but it was very poorly commented. We tried many combinations of making the different lines "true", "false", or "null" until we got the sliders to smoothly move. Another problem was that the sliders for plates 1 and 4 are horizontal, but for the sake of keeping everything unified, we decided to use our angled slider code for those two as well, just making the angle so minimal that it looked horizontal. However, there must be some issue with this strategy, because those two aren't working like that. We're going to have to sacrifice the unity and just make them regular bar sliders.

Next Day Action Plan: Fix sliders for plates 1 and 4.

Photos:
![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/IMG_0764.JPG)
Miles helping with the reassembly.

![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/25%20jam%20big%20slide.PNG)
Attempt at building slanted slider.

![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/jan%2025%20weird%20slant%20slider.PNG)
Attempt at building slanted slider on same page as others.