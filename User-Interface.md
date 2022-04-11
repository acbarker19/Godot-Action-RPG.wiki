## Add Health UI Element and Script
1. In the top menu, select **Scene** > **New Scene**
2. In the left menu, select **User Interface**
3. Rename the **Control** node as **HealthUI**
4. [Attach a script](https://github.com/acbarker19/Godot-Action-RPG/wiki/General-Godot-Information#attaching-a-script-to-a-node)
5. Add the following code to set the amount of hearts and observe the player health:
```
var hearts = 4 setget set_hearts
var max_hearts = 4 setget set_max_hearts

func set_hearts(value):
	hearts = clamp(value, 0, max_hearts)
	
func set_max_hearts(value):
	max_hearts = max(value, 1)
	
func _ready():
	self.max_hearts = PlayerStats.max_health
	self.hearts = PlayerStats.health
	PlayerStats.connect("health_changed", self, "set_hearts")
```