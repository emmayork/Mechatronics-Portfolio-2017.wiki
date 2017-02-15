Date: February 13, 2017

Plan: Final changes to PlateMover game.

Progress: When I came in today, I went to use the sliders and they weren't working, and I got a weird error I hadn't seen before in the console log. Mr. Stewart came to help me, and suggested that I rewrite "loop" (which didn't exactly address my problem, but still offered advantages). I did so, the main difference between the old and new being that instead of just checking that the plates were at home before moving one (like the old "loop"), the new "loop" checked their position AND moved them to home if they were not already. I also changes the speed and homing functions to make the plates more responsive to changes in the slider positions. 

```cpp
const float speedInMmps = 50;
const float accelInMmpsps = 100;

////////////////////////////////

 plate1Stepper.moveToHomeInMillimeters(-1, speedInMmps, maxDistInMm, plate1StepperHomePin); 
 plate2Stepper.moveToHomeInMillimeters(-1, speedInMmps, maxDistInMm, plate2StepperHomePin); 
 plate3Stepper.moveToHomeInMillimeters(-1, speedInMmps, maxDistInMm, plate3StepperHomePin); 
 plate4Stepper.moveToHomeInMillimeters(-1, speedInMmps, maxDistInMm, plate4StepperHomePin);

///^These had been "accel, speed" where they should have been "speed, maxdist"
```

Setbacks: This all seemed logical as I was writing it, but when I actually uploaded it all kinds of things went wrong. Plates were homing when they didn't need to be, plates weren't stopping at their max distances, and plates were not responding well to slider movements. Liam suggested I add some while(!plateXPos.motionComplete()){} loops, but that didn't help, and made the plates even less responsive to the sliders. I may need to revise loop again, making some kind of combo of the old and new ideas. 

Tomorrow: Fix loop.


Old Loop:
```cpp
if(plate1Pos.changed || plate2Pos.changed || plate3Pos.changed || plate4Pos.changed){ //If a slider has changed position, then:

  if (plate2Pos.value == 0 && plate3Pos.value == 0 && plate4Pos.value == 0){ //Only moves plate 1 if plates 2, 3, and 4 are at home
    plate1Stepper.setTargetPositionInMillimeters(plate1Pos.value); //sets target position to where the slider is
    plate1Stepper.processMovement(); //moves plate to slider position
  }

  if (plate1Pos.value == 0 && plate3Pos.value == 0 && plate4Pos.value == 0){ //Only moves plate 2 if plates 1, 3, and 4 are at home
    plate2Stepper.setTargetPositionInMillimeters(plate2Pos.value); //sets target position to where the slider is
    plate2Stepper.processMovement(); //moves plate to slider position
  }

  if (plate1Pos.value == 0 && plate2Pos.value == 0 && plate4Pos.value == 0){ //Only moves plate 3 if plates 1, 2, and 4 are at home
    plate3Stepper.setTargetPositionInMillimeters(plate3Pos.value);  //sets target position to where the slider is
    plate3Stepper.processMovement(); //moves plate to slider position
  }

   if (plate1Pos.value == 0 && plate2Pos.value == 0 && plate3Pos.value == 0 ){ //Only moves plate 4 if plates 1, 2, and 3 are at home
    plate4Stepper.setTargetPositionInMillimeters(plate4Pos.value * -1);  //sets target position to where the slider is ***this one is negative to account for switching the knob's side on the slider in 'dynamicPositionSlider4'
   plate4Stepper.processMovement(); //moves plate to slider position
   }
 }

```

New Loop:
```cpp
 if(plate1Pos.changed) {
    if (plate2Pos.value != 0) events::plate2Home();
    if (plate3Pos.value != 0) events::plate3Home();
    if (plate4Pos.value != 0) events::plate4Home();  
    
    plate1Stepper.setTargetPositionInMillimeters(plate1Pos.value);
    plate1Pos.changed = false;    
  }
  
  if(plate2Pos.changed) {
    if (plate1Pos.value != 0) events::plate1Home();
    if (plate3Pos.value != 0) events::plate3Home();
    if (plate4Pos.value != 0) events::plate4Home();  
    
    plate2Stepper.setTargetPositionInMillimeters(plate2Pos.value);
    plate2Pos.changed = false;
  }
  
  if(plate3Pos.changed) {
    if (plate1Pos.value != 0) events::plate1Home();
    if (plate2Pos.value != 0) events::plate2Home();
    if (plate4Pos.value != 0) events::plate4Home();  
    
    plate3Stepper.setTargetPositionInMillimeters(plate3Pos.value);
    plate3Pos.changed = false;
  }
  
  if(plate4Pos.changed) {
    if (plate2Pos.value != 0) events::plate2Home();
    if (plate3Pos.value != 0) events::plate3Home();
    if (plate1Pos.value != 0) events::plate1Home();  
    
    plate4Stepper.setTargetPositionInMillimeters(plate4Pos.value);
    plate4Pos.changed = false;
  } 

 plate1Stepper.processMovement(); 
 plate2Stepper.processMovement(); 
 plate3Stepper.processMovement(); 
 plate4Stepper.processMovement();
```