## How to Create the Enemy Bat
1. Add a new **KinematicBody2D**
2. Rename to **Bat**
3. Add an **AnimatedSprite** as a child
4. [Create the sprite animation](https://github.com/acbarker19/Godot-Action-RPG/wiki/Sprites-and-Animations#add-an-animatedsprite-for-basic-animation)
5. Move the Y offset to -12
6. Add a **Sprite** for the shadow using a shadow texture
7. Add a **CollisionShape2D** on the shadow of the bat
8. Click on the **Bat** parent node
9. [Add an **Enemy** layer](https://github.com/acbarker19/Godot-Action-RPG/wiki/Interactions#add-layers-to-determine-what-objects-can-affect-other-objects-hurtboxes)
10. In the right menu, open **Collision**, set the **Layer** to **Enemy**, and set the **Mask** to **World**