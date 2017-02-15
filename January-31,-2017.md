Date: January 31, 2017

Objective: Get the horizontal sliders to work/improve UI.

Progress Today: We fixed the horizontal sliders, so all 4 sliders looked visually pleasing and actually worked. We added the buttons for the magnet spinner to the center of the scene. 

```js
 -308, // min value of slider   **changed min max and default values to account for slider being flipped
                           0, // max value of slider
```

Lastly we made a demo function in the hardware, but have yet to add it to the UI.

```cpp
 //DEMO

void events::demo(){
  
//demo plate 1  
events::plate1Move();
events::spinSlow();
delay(slowDemoTime);
events::gradualOn();
delay(fastDemoTime);
events::spinnerButtonOff();
delay(coastDemoTime);
events::plate1Home();

//demo plate 2
events::plate2Move();
events::spinSlow();
delay(slowDemoTime);
events::gradualOn();
delay(fastDemoTime);
events::spinnerButtonOff();
delay(coastDemoTime);
events::plate2Home();

//demo plate 3
events::plate3Move();
events::spinSlow();
delay(slowDemoTime);
events::gradualOn();
delay(fastDemoTime);
events::spinnerButtonOff();
delay(coastDemoTime);
events::plate3Home();

//demo plate 4
events::plate4Move();
events::spinSlow();
delay(slowDemoTime);
events::gradualOn();
delay(fastDemoTime);
events::spinnerButtonOff();
delay(coastDemoTime);
events::plate4Home();
}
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