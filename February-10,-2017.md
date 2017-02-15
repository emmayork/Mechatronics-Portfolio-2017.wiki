Date: February 10, 2017 

Plan: Add "back" Buttons to UI.

Progress: I added "back" buttons to almost every scene in the UI - chooseGame, demo/play for InclinedPlane and PlateMover, and the "play game" or equivalent scenes for each game. I also fixed some titles and button positions to improve the overall aesthetic of the UI. 

```js
function backButtonAction(){ //transitions to previous scene when next button pressed
  stage.transitionTo('chooseGame');
```

Setbacks: For the most part, today was pretty straightforward. They mainly consisted of adding stage transitions and minor tweaks to the js files. The main problem I ran into was when I tried adding a "back" button to the ball loop scene, which was a one button scene defined in sketch. I couldn't figure out where to put the couple lines of code that added a back button, so as of right now that scene does not have a "back" button. 

Tomorrow: Final review of PlateMover game, figure out if there is anything left to be done.

![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/Capture.PNG)