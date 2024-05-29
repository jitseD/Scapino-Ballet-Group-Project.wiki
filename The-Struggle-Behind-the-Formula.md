# The Struggle Behind the Formula

For our project, we wanted implement a multi-device interaction by connecting multiple screens together to create one big screen. After some research we found some papers on this matter.

* [JuxtaPinch](https://vbn.aau.dk/ws/portalfiles/portal/201676973/Kjeldskov_C79.pdf)
* [An Interface That Relates Applications on Multiple Touch-Screen by ‘Pinching’ Gesture](https://www.researchgate.net/publication/261513473_Pinch_An_Interface_That_Relates_Applications_on_Multiple_Touch-Screen_by_'Pinching'_Gesture)

After reading through these papers, it seemed very clear how everything worked. In just 4 "simple" steps you would have the screens positioned as they are in real life.

## Step by Step

The formula seems easy and logic.

1. position screens A and B as overlapping completely
2. move screen B by the distance between swipe A’s location and screen A’scenter position
3. rotate screen B by the diﬀerence of the two devices’ directions
4. move screen B further by the distance between swipe B’s location and screen B’s center position

![swipes](https://github.com/jitseD/Scapino-Ballet-Group-Project/assets/146073513/61ad5b5b-3d79-4f74-8b17-0d736c4faf06)
![step by step](https://github.com/jitseD/Scapino-Ballet-Group-Project/assets/146073513/b4b124ca-5772-455e-a3ed-19c9921b5406)

But little did I know, it wouldn't be this easy ...

## Two Problems ...
