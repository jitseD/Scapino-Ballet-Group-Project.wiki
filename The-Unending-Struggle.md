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

With these four steps in mind I started on my project by setting up the socket server. I also started of by using Hammer.js to detect the pinching / swiping gestures since, that's how they did it in their research as well.




## Bibliography

[1] [JuxtaPinch](https://vbn.aau.dk/ws/portalfiles/portal/201676973/Kjeldskov_C79.pdf)
[2] [An Interface That Relates Applications on Multiple Touch-Screen by ‘Pinching’ Gesture](https://www.researchgate.net/publication/261513473_Pinch_An_Interface_That_Relates_Applications_on_Multiple_Touch-Screen_by_'Pinching'_Gesture)