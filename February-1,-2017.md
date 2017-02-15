Date: January 25, 2017

Objective: Reassemble hardware, look into making slanted sliders for PlateMover UI.

Progress Today: Today we added quite a few scenes to the UI. We added chooseGame, demo/play scenes for inclinedPlane and magnetSpinner, and got all the transitions between them and buttons on them working.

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
Setbacks / Challenges / Iterations: While time consuming, the tasks today were pretty easy. They mainly consisted of adding stage transitions and buttons. The only tedious part that gave us difficulty was positioning the buttons and text and dimensions of everything so that it was aesthetically pleasing in the UI. The numbers that control that in the java code are not very intuitive, so it required some trial and error.

Next Day Action Plan: Finishing touches to UI.

Photos:
![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/IMG_0764.JPG)
Miles helping with the reassembly.

![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/25%20jam%20big%20slide.PNG)
Attempt at building slanted slider.

![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/jan%2025%20weird%20slant%20slider.PNG)
Attempt at building slanted slider on same page as others.