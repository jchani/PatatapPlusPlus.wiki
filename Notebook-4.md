# Design notebook entry

## Last week's critique

During class, I showed my group one of the problems I was having - a way to show multiple instances of an animation instead of resetting the same animation every time I press keys with the same column (ex: a,b,c = col 0, w,s,x = col 1 etc.). In the critique, I received feedback on a possible solution and fully implemented that feature. The critique also helped me realize that this was a feature that needed to be accomplished otherwise the behavior of a recording would be confusing for the user. Another suggestion I received was to push my code onto Github as it would be a good way to keep track of progress - something that I have forgotten to do previously. 


## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.

In the past two weeks since the last Notebook assignment, I have made a lot of progress on my project. I have allowed for the background color of the canvas to be changed by spacebar (it cycles through colors stored within an array). Sound has been implemented, although I only have one sound in my program right now. I have around 10 sounds saved, but finding them is surprisingly time-consuming. I have implemented four more animations, and have planned the other five animations. Some of these animations, such as "Color Wheel" - rectangles of random color arranged in a circle - are quite involved, and require storing and re-drawing shapes. It was difficult to work out how to do this at first. The way P5.js works is that draw() is repeatedly called, which is used to update all the drawings/animations. Within draw(), I call "animate____ ()" (where the underline is the name of my animation) to update each of my animations. Before, I would call background(backgroundColor) to essentially create a rectangle the size of the canvas to get rid of all the animations. 

This is what would happen if I don't do that: ![](https://github.com/jchani/PatatapPlusPlus/blob/master/Sample1.png) (It's kind of cool though so I'm going to create another version of my project called musicalpainting without this one line of code.)

But doing this would erase all the previous rectangles I had created in Color Wheel so I thought about having a clear___() method for every animation to erase previous shapes (by drawing a shape with the background color).  This proved problematic, however, because these shapes would cover other animations running at the same time. Finally, I realized that I needed to have an array to store shapes between each call of draw(). 

After thinking about the recording aspect - taking into account the suggestions from the last critique - I decided that I needed to allow multiple instances of the same animation. This involved creating objects/prototypes for each animation (JavaScript's version of object orient programming), and a corresponding array to store all instances of each animation. Then, whenever a key is pressed, I would create a new animation and store it in this array, also drawing all other instances of the animation. This required fairly significant refactoring of every animation. A side effect of this refactoring is better code readability since previously I had almost all my variables stored globally (horrible coding practice, I know, which I'm blaming on my lack familiarity with JavaScript OOP). 

Multiple instances of the same animation!! In the picture below: 
![](https://github.com/jchani/PatatapPlusPlus/blob/master/Sample2.png) 

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

Time is once again the most pressing issue. There is quite a lot of menial work to be done like finding more sounds - that go well with their corresponding animation - and hosting the program on a web site. Implementing the recording aspect should not that difficult after I've refactored the code as mentioned before. After this, I can finally do user testing on my full program. 

**What questions do you have for your critique partners? How can they best help
you?**

Don't have any questions for now. 

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

Since the last Notebook entry, I've spent more than 15 hours working on the project. 
