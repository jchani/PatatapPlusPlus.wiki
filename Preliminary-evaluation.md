**Describe what you've done to evaluate your design. Have you tried it out on potential users? If so, what did you ask the users to do?**

At this point, I haven't had much of an evaluation of my actual DSL although I have received feedback on the ideal design, especially of the recording aspect. In tomorrow's class, I will have the opportunity to show my DSL to my critique group. I will ask the users to play around with it and see if anything behaves unexpectedly, and ask if the overall mapping of the key presses to animations is intuitive enough. 

**What works well? What are you particularly pleased with?**

I was impressed at the complexity of the animation I was able to implement. At first, I was afraid there would be a lag between key presses and the resulting animation, and a potentially long startup time. This is because the program initializes 9 moving circles, and dynamically sets the velocity and animation variables of the vectors from the randomly generated size of the circle, and constantly checks if each object has crossed the halfway line in the canvas before slowing down. The way P5 works is that the draw() method is continually called, and each shape is erased and redrawn at the new position coordinate depending on the velocity variable. This altered my initial conception of how to draw animations. But I was able to push the brunt of costly operations like initializing objects and random variables, and calculating the subsequent change in speed to the startup of the program so as not to delay the animations. Whether applying this approach to every animation will drastically impact the startup of the program may be an issue down the road. I was also pleased that I was able to change the color of the animation depending on the row of the pressed key. 

**What could be improved? For example, how could the user's experience be better? How might your implementation be simpler or more cohesive?**

Currently, there can only be one running instance of each animation. While Patatap also has this behavior, my recycling of each animation between the 3 keyboard rows also means that if a user presses "A" after "Q", A's animation will overwrite the running instance of Q's animation. This is quite a glaring issue as it is evident that each animation should be distinct, and it should be possible to have multiple instances of the same animation from the same key. I could solve this problem by continually adding more and more objects into the array that the draw() method iterates through but again, this may have adverse effects on speed/lag. 

**Re-visit your evaluation plan from the beginning of the project. Which tools have you used to evaluate the quality of your design? What have you learned from these evaluations? Have you made any significant changes as a result of these tools, the critiques, or user tests?**

I have not had the opportunity to do user testing, but so far I've been comparing my project with Patatap's. I think this is a fair evaluation method as I'm striving to improve on Patatap, adding the feature of recording and switching sound sets. But this means not only the additional features, but my implementation of Patatap should be easy to use. 

**Where did you run into trouble and why? For example, did you come up with some syntax that you found difficult to implement, given your host language choice? Did you want to support multiple features, but you had trouble getting them to play well together?**

Now that I've switched to working with P5, I am not entirely sure how to implement the recording aspect. All the functions in P5 deal with real-time input so my the initial way I envisioned may have to be altered. P5's key codes (the number corresponding to each key) is inexplicably different from the ascii values used by regular JavaScript, which proved to be an annoying bug to track down. 

A rather strange difficulty I'm facing right now is the newness of the P5 editor. It sometimes crashes with no explanation. There also doesn't seem to be an easy way to modularize the code as all variables and objects need to be initialized in the sketch.js file for the editor to run the project properly. I haven't found a working solution around this, but I may have to eventually switch to doing development outside of the editor. 

**What's left to accomplish before the end of the project?**

I'll need to finish all the animations, add sound and the recording aspect. 

