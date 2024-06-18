# The Unending Struggle

The main concept of this project was trying to create one big interactive screen, consisting of multiple smartphones. After some quick research, this idea seemed really easy and doable. However, it was much harder then expected.

## Research - What I expected

Before doing some research, I had no idea of how to start connecting multiple phones together. Luckily I found two papers explaining the concept in a similar 4 step approached. With a simple pinching gesture and a bit of calculations, you would have the exact positions of the screens. In fact this is how simple the principle is, or at least for the very basic ...

![image](https://github.com/jitseD/Scapino-Ballet-Group-Project/assets/146073513/a048b421-e101-49de-981e-80e41535a5ff)

The formula is the following

1. position screens A and B so they overlap completely
2. move screen B by the distance between swipe A’s location and the center of it's screen
3. rotate screen B by the difference of the two devices’ directions
4. move screen B further by the distance between swipe B’s location and the center of it's screen

![image](https://github.com/jitseD/Scapino-Ballet-Group-Project/assets/146073513/b735e3d5-55fd-4d14-ad9c-7803d4e2f991)
![image](https://github.com/jitseD/Scapino-Ballet-Group-Project/assets/146073513/6ef56dcc-f633-4a46-93d5-300eb5637a1d)


## The Process - How it actually went

With these four steps in mind I started on my project by setting up the socket server. I also started of by using Hammer.js to detect the pinching / swiping gestures since, that's how they did it in their research as well. I ended up switching to mouse and touch events for this, since this it was easier to work with.

Once i had the swipe events on the phones, all i had to do was sent the event data to the server do the 4 step formula and I would have the relative positions to on another. Or so I though ...

The problem with the given formula is that it's very wage and leaves out some of very important information, like rotations.

The first problem I occurred was related to rotating screenB. The thing with rotations in a coordinate plane is that you can't just rotate around any point you want, you will always rotate around the origin point. So in order to rotate screenB around it's center point i would have to follow these steps:

1. more screenB so that it's center is right on top of the origin point
2. rotate screenB
2. move screenB back so that it's center point is at the same spot at it was before

![image](https://github.com/jitseD/Scapino-Ballet-Group-Project/assets/146073513/9283a92b-dd22-48f3-bf2c-60c3707da31d)

Combining these steps with the steps I already did before seemed too much useless work. First move screenB, then moving it back, rotating it, and then moving it back, so instead I switch up the formula: 

1. place screenA and screenB on the origin point
2. move, screenB, rotate and move again
3. move screen B by the distance between swipe A’s location and the center of it's screen
4. move screen B further by the distance between swipe B’s location and the center of it's screen

With this I had a first problem tackled, only a few more to go.

Another problem with rotations is that once you rotate, the x and y coordinates needs to switch




## Bibliography

[1] [JuxtaPinch](https://vbn.aau.dk/ws/portalfiles/portal/201676973/Kjeldskov_C79.pdf)
[2] [An Interface That Relates Applications on Multiple Touch-Screen by ‘Pinching’ Gesture](https://www.researchgate.net/publication/261513473_Pinch_An_Interface_That_Relates_Applications_on_Multiple_Touch-Screen_by_'Pinching'_Gesture)