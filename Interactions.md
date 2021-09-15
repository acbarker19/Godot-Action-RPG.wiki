## Create a Hurtbox and Hitbox
1. Create two new scenes by pressing the **+** icon at the top
2. Save these scenes to the **Hitboxes and Hurtboxes** folder (or create it)
3. Add **Area2D** nodes to both scenes
4. Add **CollisionShape2D** nodes to both **Area2D** nodes

## Add a Hurtbox to an Object
1. Open an object's scene
2. In the left menu, click **Instance a scene file as a Node** (looks like a chain)
3. Select **Hitboxes and Hurtboxes/Hurtbox.tscn** and click **Open**
4. In the left menu, right click the Hurtbox and turn on **Editable Children**
5. Select the Hurtbox's child **CollisionShape2D**
6. In the right menu, select **Shap** > **New DESIREDShape2D**
7. In the main window, move the collision shape to the correct location and resize it