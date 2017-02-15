Date: February 13, 2017

Plan: Final changes to PlateMover game.

Progress: When I came in today, I went to use the sliders and they weren't working, and I got a weird error I hadn't seen before in the console log. Mr. Stewart came to help me, and suggested that I rewrite "loop" (which didn't exactly address my problem, but still offered advantages). I did so, the main difference between the old and new being that instead of just checking that the plates were at home before moving one (like the old "loop"), the new "loop" checked their position AND moved them to home if they were not already. I also changes the speed and homing functions to make the plates more responsive to changes in the slider positions. 

Setbacks: This all seemed logical as I was writing it, but when I actually uploaded it all kinds of things went wrong. Plates were homing when they didn't need to be, plates weren't stopping at their max distances, and plates were not responding well to slider movements. Liam suggested I add some while(!plateXPos.motionComplete()){} loops, but that didn't help, and made the plates even less responsive to the sliders. I may need to revise loop again, making some kind of combo of the old and new ideas. 

Tomorrow: Fix loop.