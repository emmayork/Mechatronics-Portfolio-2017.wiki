Date: February 1, 2017

Objective: Add scenes to Console 5 UI.

Progress Today: Today we added quite a few scenes to the UI. We added chooseGame, demo/play scenes for inclinedPlane and magnetSpinner, and got all the transitions between them and buttons on them working.

```js
 plateDemoPlay = new plateDemoPlay();
  stage.addScene('plateDemoPlay', plateDemoPlay);
  
  chooseGame = new chooseGame();
  stage.addScene('chooseGame', chooseGame);
  
  inclinedDemoPlay = new inclinedDemoPlay();
  stage.addScene('inclinedDemoPlay', inclinedDemoPlay);
  
  consoleOpeningScene = new ConsoleOpeningScene(openingSceneAction);
  stage.addScene('consoleOpeningScene', consoleOpeningScene);
  
  stage.transitionTo('consoleOpeningScene');
```
Setbacks / Challenges / Iterations: While time consuming, the tasks today were pretty easy. They mainly consisted of adding stage transitions and buttons. The only tedious part that gave us difficulty was positioning the buttons and text and dimensions of everything so that it was aesthetically pleasing in the UI. The numbers that control that in the java code are not very intuitive, so it required some trial and error.

Next Day Action Plan: Finishing touches to UI.

Photos:
![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/Screen%20Shot%202017-02-14%20at%2011.33.58%20PM.png)


![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/Screen%20Shot%202017-02-14%20at%2011.34.12%20PM.png)


![](https://github.com/emmayork/Mechatronics-Portfolio-2017/blob/master/Screen%20Shot%202017-02-14%20at%2011.34.50%20PM.png)
