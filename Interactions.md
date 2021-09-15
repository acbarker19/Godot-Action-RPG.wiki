## Create a Hurtbox and Hitbox
1. Create two new scenes by pressing the **+** icon at the top
2. Save these scenes to the **Hitboxes and Hurtboxes** folder (or create it)
3. Add **Area2D** nodes to both scenes
4. Add **CollisionShape2D** nodes to both **Area2D** nodes

## Add a Hitbox or Hurtbox to an Object
1. Open an object's scene
2. In the left menu, click **Instance a scene file as a Node** (looks like a chain)
3. Select **Overlap/Hitbox.tscn** or **Overlap/Hurtbox.tscn** and click **Open**
4. In the left menu, right click the Hitbox or Hurtbox and turn on **Editable Children**
5. Select the Hitbox or Hurtbox's child **CollisionShape2D**
6. In the right menu, select **Shape** > **New DESIREDShape2D**
7. In the main window, move the collision shape to the correct location and resize it

## Do Something When a Hurtbox is Interacted With
1. Open an object's scene
2. In the left menu, select the object's Hurtbox
3. In the right menu, open the **Node** tab
4. Double click **Area2D** > **area_entered**
5. Click **Connect** to create function in the object's script
6. Add code to the function
  * To play an animation and destroy an object in a better way, add the following:
```
func create_effect():
	var EffectObjectName = load("res://Effects/EffectObjectName.tscn")   // drag the effect file into the load() function to easily get the correct path
	var localEffect = EffectObjectName.instance()
	var world = get_tree().current_scene   // gets the uppermost world node
	world.add_child(localEffect)
	grassEffect.global_position = global_position   // adds the destruction animation in the same position as the current object
		
func _on_Hurtbox_area_entered(area):
	create_effect()
	queue_free()   // destroys the current object
```

## Move a Hitbox During an Animation
1. Open an object's scene
2. In the left menu, add a **Position2D** node and rename it to **HitboxPivot**
3. Position **HitboxPivot** where desired
4. Drag the Hitbox into **HitboxPivot** to make it a child
5. In the left menu, click on **AnimationPlayer** to open the animation menu at the bottom
6. Select a good frame to represent the animation
7. In the left menu, click on the Hitbox
8. Position the Hitbox where desired
  * If needed, click the Hitbox's **CollisionShape2D** and click the **Shape** in the right menu to change the radius or height
9. In the left menu, select **HitboxPivot**
10. In the right menu, select **Node2D** > **Transform** and click the key icon next to **Position**, **Rotation Degrees**, and/or **Scale**
11. Make sure the key is moved to the first frame in the bottom menu
12. Add more keys to other frames or animations

## Hide a Hitbox When an Animation is Complete
1. Open an object's scene
2. In the left menu, click on **AnimationPlayer** to open the animation menu at the bottom
3. In the left menu, click on the Hitbox's **CollisionShape2D**
4. In the bottom menu, move to the frame where the Hitbox should be enabled
5. In the right menu, select **CollisionShape2D** and click the key icon next to **Disabled**
6. In the bottom menu, move to the frame where the Hitbox should be disabled
7. In the right menu, select **CollisionShape2D**, check **Disabled**, and click the key icon next to it
8. Add more keys to other frames or animations
9. If the hitbox should be disabled at launch, move off of any other keyframes, and check **Disabled** 