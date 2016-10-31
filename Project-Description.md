# Project description

## Motivation
This project aims to allow people to create music and animations in an enjoyable, intuitive way from their keyboard - turning the keyboard into a musical and visual playground. The goal is to allow users to experience visual music and create melodies in this non-traditional environment. 

At the moment, http://patatap.com/, which describes itself as a "portable animation and sound kit", does this quite well. Each letter from A-Z has a unique sound and animation, while the spacebar changes the background color. But certain things can be improved. The main feature I would want to implement is the ability to save sequences of sound "layers". Users would be able to save their creations and gradually build up towards their own masterpiece. Rather than having the same 26 sounds in Patatap, it would be interesting to expand this to different sets of sounds. This could allow for many different possibilities like a sound set of drum noises, hip hop beats, bird calls, or a set where all keys on the left are chords. With these different sound sets and the ability to record sequences, the potential for creativity is endless. 

Creating visual music on a computer requires some sort of programming language or GUI. A DSL makes sense over a general purpose programming language because it takes away the programming and programming know-how required to create animations and sounds in a GPL like JavaScript or a DSL like CSS (whose main domain is organization of content, no animation). A DSL on a computer is also intuitively easier to use for this purpose than a GUI as a keyboard resembles the keys of an instrument much more than mouse clicks and drags. 

## Language domain
The domain is user-generated music and animations. There isn't a specific audience this project targets - anyone who wants create music and animation or take a break from work will find this enjoyable, ideally. 

Patatap was my inspiration for this project so it will no doubt have a major influence on both language design and implementation. It's clear that a project in this domain should ideally be accessible online for both convenience and outreach - kind of defeats the spontaneity and ease of the DSL if you had to download it first as a program. 

## Language design
An intuitive way to create music and animations, and allow sequences of sound layers to be added and deleted. 

The user should be able to toggle between playing with sound and animations in real-time and recording mode. In real-time mode, when the program runs, it will continuously look for keyboard input and play the corresponding unique sound and animation. The tentative design for the recording mode is to record for a predetermined (or user-determined, but within a maximum) length of time. After that duration is over, it will continuously play all the sequences of sound and animation that have been recorded, and allow a user to record more or delete any layer of sound. Details of this mode have not been fully determined as there could be additional features such as choosing certain layers to be played (but not deleting the other layers). 

Any errors that could occur in web development could potentially occur in my program. There could potentially be browser differences or a user that has disabled JavaScript. I could handle these issues by having error messages that handles these cases to allow my program to fail gracefully. If a user were to press a key that has an undefined behavior in my language, I could simply ignore it. 