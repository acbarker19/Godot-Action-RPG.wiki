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

## Allow Enemy Bat to be Attacked
1. Open the **Bat** scene
2. [Add a hurtbox)(https://github.com/acbarker19/Godot-Action-RPG/wiki/Interactions#add-a-hitbox-or-hurtbox-to-an-object)
3. [Set the hurtbox's **Layer** and **Mask**](https://github.com/acbarker19/Godot-Action-RPG/wiki/Interactions#add-layer-collision-to-hitboxes-and-hurtboxes)
4. [Add a function when the bat is hurt](https://github.com/acbarker19/Godot-Action-RPG/wiki/Interactions#do-something-when-a-hurtbox-is-interacted-with)