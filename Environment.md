## How to Create a Level
1. Click the **+** button at the top of the main window
2. Select **2D Scene** in the left menu
3. Save the scene to the desired folder

## How to Create a Collidable Environment
1. Click on the World node
2. Add a new **StaticBody2D**
3. Add a new **CollisionPolygon2D**
4. If desired, [turn on grid snapping](https://github.com/acbarker19/Godot-Simple-RPG/wiki/General-Godot-Information#toggle-grid-snapping-in-the-main-window)
5. Make sure the **CollisionPolygon2D** node is selected
6. Click the **Create points** button in the top menu (Looks like a green square with a + icon)
7. Create a shape by clicking points and connect the last point to the first one
8. If you wish to see the collision shapes when playing the game, go to **Debug** in the window menu and select **Visible Collision Shapes**

## How to Manage When Objects are Behind Other Objects (YSort)
A YSort node will compare the Y position of every child node and display the object that is further down in front.
1. Select the world node
2. Select **Add Child Node**
3. Select **YSort**

Make sure objects' base areas are set up for correct YSorting. For example, the player will want to be YSorted using their feet rather than the middle of their body. To do this, you must:
1. Click the object's Open in Editor button (Looks like movie clapperboard)
2. Select the **Sprite**, **CollisionShape2D**, and other relevant child nodes
3. Move the selected nodes up or down so the base area is on the scene's origin. With the player example, the player's feet would be over the scene's origin.

## How to Create a Repeating Background Using Sprite Nodes
This is a longer method but is the way repeating textures are originally meant to be set up.
1. Click the World node
2. Select **Add Child Node**
3. Select **Sprite**
4. In the right menu, uncheck **Offset** > **Centered**
5. In the right menu, check **Region** > **Enabled**
6. Expand the texture to the desired size using the handles in the editor window, the handles in the **TextureRegion** tab of the bottom menu, the **Transform** > **Position** and **Region** > **Rect** values in the right menu
7. Click the sprite texture file in the bottom left menu
8. Select the **Import** tab in the top left menu
9. Select **Flags** > **Repeat** to **Enabled** and reimport

## How to Create a Repeating Background Using TextureRect Nodes
This is a quicker method but possibly has drawbacks due to it being a control node mainly meant for UI.
1. Click the World node
2. Select **Add Child Node**
3. Select **TextureRect**
4. Drag the texture file from the bottom left menu to **Texture** in the right menu
5. In the right menu, select **Stretch Mode** > **Tile**