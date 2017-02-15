Date: February 14, 2017

Plan: Fix "loop".

Progress: After much trial and error, I ended up changing "loop" back to how it originally had been, though there are still some irregularities and periods where nothing works. I also discovered that the current code still allows users to theoretically cause a major collision between plates, but I could not figure out any way to avoid that today.

Setbacks: I tried many different ideas in loop, like Liam's while(!plateXPos.motionComplete()){} loop in many different places, different ways of trying to get the plates to home, talked to Mr. T and Will about possibly homing everything simultaneously using an array (which ultimately wouldn't work because I would have to home 3 plates at once, not all 4, and it would have to be able to do any combination of the 3 I wanted, which would be very complicated if not impossible).
Tomorrow: Final review of PlateMover game, figure out if there is anything left to be done. Another issue that is getting on my nerves is the fact that the slanted sliders have to be touched in very specific places to work, a problem I've looked at many times and haven't found an answer to.

Tomorrow: Figure out if it is going to be possible to inhibit collision attempts, find out if it is worth it to adjust the touch sensing of the slanted sliders, and if possible, get the ball track piston working again so that I can leave this console. 