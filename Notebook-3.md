# Design notebook entry

## Last week's critique

**TODO:** Fill in this part with a summary and reflection on the critque you
received for last week's work. Answer questions such as:  How, specifically, did
the feedback help improve the project? Did the feedback point out or offer
something you hadn't considered? Did it help you make a design decision? Was it 
helpful in addressing the most pressing issues in your project? How will you
incorporate the feedback into your work? Will you change something about the 
design, implementation, or evaluation as a result?

Definitely agreed with last week's critique on when to stop trying to extend Patatap. Based on our conversations, it seemed that the write-in-real-time-then-play way of recording seemed intuitive. The link Anna found was quite interesting, and it was cool to see the differences in colors, animations style and approaches to sounds that each project took. I haven't had time to play around with the other ones yet, but I can see it being a source of inspiration down the road!

## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.

This week I made big strides in design and implementation. I decided to ditch extending Patatap because it was too time consuming and confusing to try to understand how the code functions and the dependencies between files. In terms of design, I decided that it would be more realistic to have each row of the keyboard correspond to a certain color palette. For A-Z, there are three rows of letters, so currently I have the following main colors: topmost = orange, middle = orange and bottom = turquoise. Then key's "column" would determine the actual animation - where "column" is the key's position relative to the leftmost one in that row (ex: col of a = 0, col of s = 1, col of d = 2 etc.). This would mean that "Q", "A" and "Z" would have the same animation but in different colors. This would drastically reduce the number of total animations (from 26 to 10, the length of the top row). Choosing to overlap the animations of keys in this way also makes sense from a user's perspective because the keys with the same column and different rows (ex: a and q) are the hardest to press consecutively since they are pressed with the same fingers. 

In terms of implementation, I worked quite extensively on learning P5.js, specifically how to implement moving objects. There was a very cool animation in the source code provided on the P5 website, so I modified it to work in my program: deleting certain aspects and increasing the velocity of the moving circles. A picture of an animation doesn't really do it justice so I'd be happy to show it in class. Currently, I only have this one animation working, but I have the entire system reading input and drawing animations in place so it would not be difficult to add more. I will definitely focus on adding simpler ones for now and improving on them if I have enough time. 


## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

The lack of time is probably the most pressing issue as I have not implemented as much as I would have liked at this point. There is also the challenge of adding sound, and obviously the recording aspect. 

**What questions do you have for your critique partners? How can they best help
you?**

Don't have any for now. 

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I worked 8 hours this week. 2.5 hours trying to understand Patatap's source code and ultimately designing my own version. 5.5 hours learning P5 and implementing the animations and systems aspects of it. 