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

## Add Knockback When the Enemy Bat is Attacked
Add the following code to the **Bat** script:
```
var knockback = Vector2.ZERO

func _physics_process(delta):
	knockback = knockback.move_toward(Vector2.ZERO, 200 * delta)
	knockback = move_and_slide(knockback)

func _on_Hurtbox_area_entered(area):
	knockback = area.knockback_vector * 120
```
Add a script to any hitbox that will knock back the bat with the following code (in this project, this is applied to the **SwordHitbox**):
```
var knockback_vector = Vector2.ZERO
```
Add the following code to any object that will control the hitbox (in this project, this is applied to the **Player**):
```
onready var objectHitbox = $DesiredHitboxForObject

func _ready():
	objectHitbox.knockback_vector = roll_vector

func move_state(delta):
	var input_vector = Vector2.ZERO
	// code to set input_vector...
	
	if input_vector != Vector2.ZERO:
		roll_vector = input_vector
		objectHitbox.knockback_vector = input_vector
```

## How to Create Enemy Stats
1. Create a new scene using the + icon near the top middle of the screen
2. In the left menu, select **Other Node** and add a **Node** to the scene
3. Save the scene as **Stats.tscn**
4. Add a script to the **Node**
5. Add the following code and anything additional that would apply to all enemies:
```
export(int) var max_health = 1
onready var health = max_health   // onready will make sure health is equal to whatever value is set for the scene that implements Stats rather than the initial max_health value of 1
```
Look in General Godot Information to see the explanation for [export var](https://github.com/acbarker19/Godot-Action-RPG/wiki/General-Godot-Information#export-var)

## How to Add Stats to the Bat Enemy
1. Open the **Bat** scene and select the **Bat** parent node
2. In the left menu, click the **Instance a scene file as a Node** button (Looks like a chain)
3. Select **Stats**
4. Inside the **Bat** script, add the following:
```
onready var stats = $Stats
```
5. In the scene editor, select the **Stats** node
6. In the right menu, increase **Script Variables** > **Max Health** to the desired amount