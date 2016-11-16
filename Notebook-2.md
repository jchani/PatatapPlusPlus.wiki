# Design notebook entry

## Last week's critique

I agree with Woky's observation that the use of the "Beat" and "." of the write-then-play method is not immediately obvious, and her overall opinion of the write-in-real-then-play method as being more intuitive. My first instinct was to design the recording aspect in real-time, but I included this other option just to explore all possible forms of syntax and see whether real-time was truly superior. She raised a good question - whether a chart will display all the possible color schemes that a user can choose with numbers. This reflects a broader question of whether users will be able to see the sounds/animations corresponding to each key in some sort of display, as well as the current color and sound kit. It seems like all of these things would be interesting to have, but for the sake of limited time it would be a stretch goal. As well, the former seems to reduce the mystery and sense of discovery users experience with the original Patatap language. For now, it would be easy enough for the user to press keys and immediately see the color/animation/sound (through trial and error like the original Patatap). 


## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.


After speaking with Prof. Ben last week, I was able to clarify the distinction between the input/syntax of the language and the intermediate representation itself. His main suggestion was to focus on the intermediate representation and output of the language, before moving towards the syntax and input of the user. In this way, it would be easy to see what is easy or difficult to create in the syntax. For now, it seems that write-in-real-time-then-play is better syntactically because Patatap works that way already as Woky pointed out, and as I mentioned previously, there is no need for error messages to as invalid keys can just be ignored. The main reason I like it more is because there is almost no explanation needed - the meaning/significance of "Beat" and "." is not obvious as Woky pointed out - and it is very easy for users to create recordings that turn out as expected. With the syntax of the write-then-play, the animation/sound output may be unexpected and may need several trial and error iterations just to get a simple sequence of sounds in the timing that the user wants.  

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I'm behind and it seems that it would be quite difficult to extend Patatap because of the sheer amount of unfamiliar code I would have to read through and understand (doesn't help that there aren't many helpful comments) before adding my own. I'd have to give it a earnest try and decide whether it is feasible, and if not, then design and create a simplified version of Patatap and add the features that I want. 

**What questions do you have for your critique partners? How can they best help
you?**

There isn't much work at the moment to critique, but I imagine next week I would have a lot more substance to be evaluated. 

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I worked about 3 hours this week. 