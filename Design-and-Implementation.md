# Language design and implementation overview

## Language design

The language will take keystrokes from A-Z as input for sound and animations (same as the original language of Patatap, with additional features), to record layers/sequences and output them. Data interpretation is the computational model of this DSL as keystrokes are turned into each key's corresponding sound and animation. Currently, I am trying to decide between two ways the user can write programs in the language. Both include the ability to toggle between the real-time play (the original Patatap) and the recording mode (my project, Patatap++). One is through a GUI input area on a part of the webpage similar to the Context-Free DSL to create images, and then to click a play button/key (write, then play). The other way is to just take in the keystrokes in real-time for a particular length of time, and then be able to hit play (write in real-time, then play). Both would allow the user to create layers/sequences of sound and animations, that will play at the same time. 

In the write-then-play way, I envision the duration of all layers are defined by "Duration (# of secs)", and the length of time elapsed between each key is defined by "Beat (# of secs)". Each layer is defined by "Layer: ", and the specific color scheme is defined by "Color (#)" and the sound set is defined by "Sound (#)". All of these attributes will be separated by commas. Note that the number of keys allowed in a layer is the duration divided by beat. Note that the colon is what separates the definition of these attributes from the actual written program as there could very much be a program with this exact sequence of characters. In this method, the "." can be used to allow for no sound and animation to play in that moment of time. All errors I could simply display with a pop-up at run-time. Potential errors include: incorrectly typed attributes or order of attributes, more keys then the duration/beat allows, or keys outside the valid range (not A-Z). Alternatively, these keys outside the valid range in the recording part could simply be ignored. 

In the write-in-real-time-then-play way, these layers would be defined by a GUI that can be navigated with arrow keys. As there are no words used to define duration or beat in this way, there is no need for error-checking. Keys outside the valid range in the recording or navigation of the GUI can be ignored. 

There are no DSLs in this domain like this, as far as I know. In class, we saw sound/music DSLs with a grid-like GUI (one on a mobile app, one in Excel) where the x-axis corresponds to time and the y-axis corresponds to pitch. 

## Example computations

In the write-then-play way: 
```
Duration 5, Beat 1,
Layer, Color 1, Sound 1: ad.ad
Layer, Color 2, Sound 3: .b.b.
Layer, Color 1, Sound 5: zxyzz
```

In the real-time-write-then-play way (Note: this is not the literal input, but describes what the user would input to get the equivalent sequences as the example above. All key-presses are separated by a 1 second pause, and each line represents a different layer. Before each layer the user can press a certain key to select the color scheme and another key to select the sound set):
```
ad (pause) ad
(pause) b (pause) b (pause)
zxyzz
```
## Language implementation

In deciding the host language, one of the main factors was how well I knew each language as well as their "DSL features". Going with JavaScript makes sense as the animations and sounds in the original Patatap are all written in JavaScript and CSS. In the two different approaches of writing my language, the expressiveness is quite limited, so there should not be a need for an external approach. If I go with the write-then-play way, then there will be more complicated parsing involved, but it should be able to be done internally in JavaScript. Likewise, the other way can be done in JavaScript. 
