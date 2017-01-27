Date: January 23, 2017

Objective: Replace motor if possible, and make the changes to PlateMover code that Mr. Tran suggested in my performance review on Friday.

Progress Today: Mr. Shaeer was needed to press the blue part onto the new DC motor before we could reassemble the hardware, and he was unavailable so no progress was made there. I went through all the PlateMover C++ file and added detailed comments and adjusted the format according to Mr. Tran's suggestions, knowing, like Mr. Tran said, that future students will need these comments to make sense of the file.

```cpp
if(plate1Pos.changed || plate2Pos.changed || plate3Pos.changed || plate4Pos.changed){ //If a slider has changed position, then:

  if (plate2Pos.value == 0 && plate3Pos.value == 0 && plate4Pos.value == 0){ //Only moves plate 1 if plates 2, 3, and 4 are at home
    plate1Stepper.setTargetPositionInMillimeters(plate1Pos.value); //sets target position to where the slider is
    plate1Stepper.processMovement(); //moves plate to slider position
}
```

Setbacks / Challenges / Iterations: We were unable to make progress on the reassembly of the PlateMover. The commenting and editing of the code was mostly busywork. The only challenge was that there was a block of code that Doug put in that nobody really knows the purpose of.  

'''cpp
//Doug made this, nobody knows what it does:
void motor(bool engaged, int waitTime){
  int value = (engaged == true) ? HIGH: LOW;
  digitalWrite(motorPiston, value);
  
  if (waitTime > 0) {
      delay(waitTime);
  }
  
}   
'''

Next Day Action Plan: Get hardware reassembled.

Photos:
![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/IMG_0759.JPG)   
Our disassembled game. The part in my hand holds the motor, once we get it put in.