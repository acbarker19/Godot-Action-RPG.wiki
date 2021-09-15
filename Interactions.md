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