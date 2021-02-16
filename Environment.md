## How to Create a Collidable Environment
1. Click on the World node
2. Add a new **StaticBody2D**
3. Add a new **CollisionPolygon2D**
4. If desired, [turn on grid snapping](https://github.com/acbarker19/Godot-Simple-RPG/wiki/General-Godot-Information#toggle-grid-snapping-in-the-main-window)
5. Make sure the **CollisionPolygon2D** node is selected
6. Click the **Create points** button in the top menu (Looks like a green square with a + icon)
7. Create a shape by clicking points and connect the last point to the first one
8. If you wish to see the collision shapes when playing the game, go to **Debug** in the window menu and select **Visible Collision Shapes**