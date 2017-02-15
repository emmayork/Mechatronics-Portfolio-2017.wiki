Date: January 31, 2017

Objective: Get the horizontal sliders to work/improve UI.

Progress Today: We fixed the horizontal sliders, so all 4 sliders looked visually pleasing and actually worked. We added the buttons for the magnet spinner to the center of the scene. Lastly we made a demo function in the hardware, but have yet to add it to the UI.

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
Setbacks / Challenges / Iterations: Today's progress was smooth, which is why we got so much accomplished. The only stumble we ran into was when we were making the horizontal slider for plate 4, we realized we had to change the max value to be negative and set the right end of the slider to 0 (because this slider is a mirrored version of a normal slider, intended to reflect the way the plates actually look in the game). 

Next Day Action Plan: Add scenes to the UI for choosing which game to play and choosing between "play" and "demo".

Photos:
![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/IMG_0764.JPG)
Miles helping with the reassembly.

![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/25%20jam%20big%20slide.PNG)
Attempt at building slanted slider.

![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/jan%2025%20weird%20slant%20slider.PNG)
Attempt at building slanted slider on same page as others.