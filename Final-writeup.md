##Introduction
This project aims to allow people to create music and animations in an enjoyable, intuitive way from their keyboard - turning it into a musical and visual playground. The goal is to allow users to experience visual music and create melodies in this non-traditional environment. 

At the moment, one of the best languages in this domain is http://patatap.com/, which describes itself as a "portable animation and sound kit". Each letter from A-Z has a unique sound and animation, while the spacebar changes the background color. 

This one-to-one mapping between keys and sounds is something I have adopted in my language although animations are only unique by each row of the keyboard. The main feature I have added is the ability to record sequences of animations and sounds. Users would be able to record their creations and gradually build up towards their own masterpiece. Rather than having the same 26 sounds in Patatap, it would be interesting to expand this to different sets of sounds. Currently I only have two sound sets, but in the future, more sets can be added easily. In this way the language's extensibility is almost limitless. With these different sound sets and the ability to record sequences, the potential for creativity is amplified. 

##Language Design

A user presses keys from A-Z, using spacebar to toggle through colors and sound sets, and the return key to toggle between real-time and recording mode. Using a general-purpose programming language, the user would have to design and implement each of these animations and sounds. Patatap would allow users to do accomplish the same thing as my language, but lacks the diversity of the sounds and ability to record sequences. 

My language takes as input key presses and translates these into animations and sounds, so the computation model that best describes it is data interpretation. The user can toggle between real-time and recording modes, which is essentially setting the program to execute in real-time or store the key presses and other data in an array that is be repeatedly iterated over. 

Error handling is minimal. Keys for which there is no programmed behavior will not affect the program at all, so there is no need to handle these input errors. The nature of the program makes it difficult to show a meaningful sample of input and corresponding output, although I plan to make a video showcasing this in the future. 

##Language implementation

My DSL was fully implemented in JavaScript. It's suitable for my language because I wanted it to run on a browser to be easily accessible and shared by users. The language strives to be easy and fun to use, so the lack of an installation process is in line with these goals. 

Is yours an external or an internal DSL (or some combination thereof)? Why is that the right design?
Provide an overview of the architecture of your language: front, middle, and back-end, along with any technologies used to implement these components.
"Parsing": How does your DSL take a user program and turn it into something that can be executed? How do the data and control structures of your DSL connect to the underlying semantic model?
Intermediate representation: What data structure(s) in the host language do you use to represent a program in your DSL?
Execution: How did you implement the computational model? Describe the structure of your code and any special programming techniques you used to implement your language. In particular, how do the semantics of your host language differ from the semantics of your DSL?
Note: Your language implementation overview can serve as a good first draft of language implementation section.

Evaluation: Provide some analysis of the work you did. In particular:

How "DSL-y" is your language? How close or far away is it from a general- purpose language?
What works well in your language? What are you particularly pleased with?
What could be improved? For example, how could the user's experience be better? How might your implementation be simpler or more cohesive? Are there more features you'd like to have? Does your current implementation differ from your larger vision for the language?
Re-visit your evaluation plan from the beginning of the project. Which tools have you used to evaluate the quality of your design? What have you learned from these evaluations? Have you made any significant changes as a result of these tools, the critiques, or user tests?
Where did you run into trouble and why? For example, did you come up with some syntax that you found difficult to implement, given your host language choice? Did you want to support multiple features, but you had trouble getting them to play well together?


