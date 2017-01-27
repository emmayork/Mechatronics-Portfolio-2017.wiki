Date: January 25, 2017

Objective: Reassemble hardware, look into making slanted sliders for PlateMover UI.

Progress Today: Kevin, Miles, Danielle, and I reassembled the entire game. Then Danielle and I checked that everything was still working, which it mostly was. We had to change the spinslow code to spin slightly faster, but other than that everything was back to normal. Finally we got to work on the sliders, but we haven't gotten them to work quite yet (although we have some deformed-looking sliders appearing in the UI.

'''cpp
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
'''
Setbacks / Challenges / Iterations: While reassembling, we were once again slapped in the face by the reality of how poorly the hardware of this game was designed. We needed to screw together two spacers with a metal loop in between them, with two pieces of acrylic on the top and bottom. The issue was that only the top piece of acrylic was tapped, so a screw coming from the bottom had nothing holding it in place. We eventually, through trial and error, found that screwing a very long screw from the bottom layer of acrylic through both spacers and the metal loop into the tapped top layer of acrylic held everything together. We're not sure if that's how it was intended to be secured in place, but we didn't have the foresight to make note of that before taking it apart, so it's just going to have to work. We'll revisit if that presents an issue. Our work on the slanted sliders isn't going very well. We're on the right track, but the images that appear on the UI are far from a functional slider.  

Next Day Action Plan: Finish sliders, write demo code.

Photos:
![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/IMG_0764.JPG)
Miles helping with the reassembly.

![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/25%20jam%20big%20slide.PNG)
Attempt at building slanted slider.

![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/jan%2025%20weird%20slant%20slider.PNG)
Attempt at building slanted slider on same page as others.