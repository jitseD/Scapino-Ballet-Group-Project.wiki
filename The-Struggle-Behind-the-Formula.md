# The Struggle Behind the Formula

For our project, we wanted implement a multi-device interaction by connecting multiple screens together to create one big screen. After some research we found some papers on this matter.

* [JuxtaPinch](https://vbn.aau.dk/ws/portalfiles/portal/201676973/Kjeldskov_C79.pdf)
* [An Interface That Relates Applications on Multiple Touch-Screen by ‘Pinching’ Gesture](https://www.researchgate.net/publication/261513473_Pinch_An_Interface_That_Relates_Applications_on_Multiple_Touch-Screen_by_'Pinching'_Gesture)

Both papers approached the positioning of the screens in the same way. After reading their methods, it seemed very clear how everything worked. In just 4 "simple" steps the screens would be positioned correctly.

## Step by Step

The formula seems easy and logic.

1. position screens A and B as overlapping completely
2. move screen B by the distance between swipe A’s location and screen A’s center position
3. rotate screen B by the difference of the two devices’ directions
4. move screen B further by the distance between swipe B’s location and screen B’s center position

![swipes](https://github.com/jitseD/Scapino-Ballet-Group-Project/assets/146073513/61ad5b5b-3d79-4f74-8b17-0d736c4faf06)
![step by step](https://github.com/jitseD/Scapino-Ballet-Group-Project/assets/146073513/b4b124ca-5772-455e-a3ed-19c9921b5406)

But little did I know, it wouldn't be this easy ...

## Two Problems ...

With this step by step guide, it was very easy to convert it to code.

`
clientA = {
screenHeight: 
screen width: 
};

const calculateRelativePositions = (participantA, participantB, swipeA, swipeB) => {
    
    const screenWidthA = participantA.screenWidth;
    const screenHeightA = participantA.screenHeight;
    const screenWidthB = participantB.screenWidth;
    const screenHeightB = participantB.screenHeight;

    // Centers of the screens
    const centerX_A = screenWidthA / 2;
    const centerY_A = screenHeightA / 2;
    const centerX_B = screenWidthB / 2;
    const centerY_B = screenHeightB / 2;

    // Step 1: Overlap screens completely (this is the initial assumption)

    // Step 2: Move screen B by the distance between swipe A’s location and center position of screen A
    const deltaX1 = swipeA.deltaX - centerX_A;
    const deltaY1 = swipeA.deltaY - centerY_A;

    // Calculate the new position of screen B after the first move
    let newPosX_B = deltaX1;
    let newPosY_B = deltaY1;

    // Step 3: Rotate screen B by the difference of the two devices’ directions
    const angleDifference = swipeB.direction - swipeA.direction;

    // For simplicity, we assume the screen rotation is around the center of the screen
    // Calculate rotation in radians
    const angleInRadians = angleDifference * (Math.PI / 180);

    // Rotate screen B around its center (rotation transformation)
    const rotatedPosX_B = newPosX_B * Math.cos(angleInRadians) - newPosY_B * Math.sin(angleInRadians);
    const rotatedPosY_B = newPosX_B * Math.sin(angleInRadians) + newPosY_B * Math.cos(angleInRadians);

    // Step 4: Move screen B further by the distance between the location of swipe on screen B and center position of screen B
    const deltaX2 = swipeB.deltaX - centerX_B;
    const deltaY2 = swipeB.deltaY - centerY_B;

    // Final position of screen B
    const finalPosX_B = rotatedPosX_B + deltaX2;
    const finalPosY_B = rotatedPosY_B + deltaY2;

    // Return the relative position and rotation
    return {
        posX: finalPosX_B,
        posY: finalPosY_B,
        rotation: angleDifference
    };
};
`

### Rotating the Screens