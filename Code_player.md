# Player documentation

## `player.h`

```c
extern struct enemy_manager* get_enemy_manager();
```

This function is declared as `extern` and is initialized in `enemy.c`.<br>
Detailed explanation can be found [here][1].<br>
@return the enemy manager



<br>---<br>



```c
typedef struct player_ship {
	SDL_Vertex shape[3];
	SDL_Vertex reference_shape[3];
	int health;
	int score;
} Player_ship;
```

This declares a new type definition `Player_ship` which will represent the player object.<br>
@member shape[]: simple triangle vertex shape, will be rendered as the controllable character<br>
@member reference_shape[]: same triangle as `shape`, which will MOVE with the player, but will not be rotated. This is uses as reference for movement calculations<br>
@member health: is actually not used in the project, but provided to maybe enable a health-system in the future<br>
@member score: player score. This increases if enemy destroyed or decreases if window border is hit<br>



<br>---<br>



```c
void create_player(Player_ship* player);
```

This initializes the player object from the `typedef Player_ship`. It sets the default values for each member.<br>
@param player: this passes an object from `typedef Player_ship` as reference of which the values shall be set.<br>



<br>---<br>



```c
bool got_hit_by_enemy(struct enemy_manager* EM);
```

This iterates through the map of enemies and checks if the distance of that enemy relative to the player is smaller or equal to the radians of the enemy.<br>
@param EM: a reference of an enemy manager of type `struct enemy_manager`<br>
@return TRUE if distance from enemy relative to player is smaller or equal to the radians of the enemy<br>



  [1]: https://github.com/LEMMIIX/shooty-triangle/wiki/Code_enemy
