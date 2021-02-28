## Remove Blurry Edges from Sprites
Some images will have blurry edges when imported. To avoid this:
1. Click on the image
2. In left menu, turn off **Filter**
3. Reimport
4. Click **Preset**
5. Select 2D Pixel
6. Reimport
7. Click **Preset**
8. Click **Set as Default for 'Texture'**

## How to Attach a Spritesheet to an Object
1. Click on the Sprite
2. Drag the player spritesheet from the file browser in the bottom left to the **Texture** area in the right menu
3. Set **Hframes** to the number of textures in the spritesheet

## How to Add an Animation to an Object
1. Open the object's scene
2. Add an **AnimationPlayer** node
3. In the bottom menu, select **Animation** > **New**
4. Name animation and press **OK**
5. In the bottom right, you can the duration of the snap and choose seconds or frames
6. On the right side of the bottom window next to the watch icon, you can set how long the animation lasts
7. Select the **Sprite** node
8. In the right window, scroll to **Animation** > **Frame**
9. Set the starting frame and press the button next the **Frame** field (Looks like a key with a +)
10. Press **Create** in the popup window
11. Increase the frame if needed and add more keyframes until the animation is finished
12. Make sure you end on the frame of the next animation. For example, if you are doing a running animation, you will want to start with the first frame being the start of the run, and the last frame will be normal standing frame. That way, the character will either take a step and continue running or come to a stop.
13. If you wish to loop the animation, you can press the **Animation Looping** button in the bottom menu (Looks like two arrows looping around)

## Select the Starting Animation of an Object
1. Open the object's scene
2. Click the **AnimationPlayer** node
3. In the bottom menu, click the dropdown and select the animation that will be the starting animation
4. In the bottom menu, click the **Autoplay on Load** button (Looks like an arrow pointing right with an **A** in it)

## Play an Animation
In an object's script, you must add the following variable:

`onready var animationPlayer $AnimationPlayer`

Note that **$AnimationPlayer** may be named differently if you have renamed the **AnimationPlayer** node. To call an animation, you must use:

`animationPlayer.play("AnimationName")`

## Add an Animation Tree for Controlling When Different Animations Play
1. Open the object's scene
2. Add an **AnimationTree** node
3. In the menu on the right, select **Anim Player** > **Assign**
4. In the popup window, select the object's **AnimationPlayer**. To create one, [follow these steps](https://github.com/acbarker19/Godot-Action-RPG/wiki/Sprites-and-Animations#how-to-add-an-animation-to-an-object).
5. Select **Tree Root** > **New AnimationNodeStateMachine**
6. Check the **Active** checkbox in the right menu

## Adding Basic Animations and Transitions to AnimationTrees
1. Open the object's scene
2. Select an **AnimationTree** node
3. In the bottom menu, right click, select **Add Animation**, and choose an animation to add
4. Repeat step 7 to add another animation
5. Click the **Connect nodes** button (Looks like a line with a triangle going through it)
6. Drag a transition between the two animations. If desired, create transitions going both directions.
7. Edit the option in the menu on the right. **Switch Mode** will set when an animation should play. **Auto Advance** will make a transition always occur automatically between the animations, such as the Idle animation always occurring after the Run animation.
