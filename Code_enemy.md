# Enemy documentation

## `enemy`

```c
#define MAX_ENEMIES 128
```

Allowed number of enemies in the pool.<br>



&nbsp;

---

&nbsp;



```c
typedef struct enemy {
	float center_x;
	float center_y;

	float direction_vec_x;
	float direction_vec_y;

	float health;
	
	union {
		S_Hex hex;
	} shape;
} Enemy;
```

This struct represents a hostile object meant for the player to shoot.<br>
@member center_x: center of the enemy object on the X-axis.<br>
@member center_y: center of the enemy object on the Y-axis.<br>
@member direction_vec_x: direction vector the enemy if moving to along the X-axis<br>
@member direction_vec_y: direction vector the enemy if moving to along the Y-axis<br>
@member health: life counter of enemy (not actually used, I was lazy)<br>
@member shape: the shape the enemy can take the form of<br>

Usage:

```c
/**
 * You SHOULD NOT use this directly
 * Use `create_enemy` instead
*/
```



&nbsp;

---

&nbsp;



```c
struct enemy_manager {
	unsigned int size;
	Enemy* live_enemies[];
};
```

This represents a collection of current active enemies, that are rendered on the screen.<br>
@member size: current size of the `live_enemies` array<br>
@member live_enemies: array of pointers to enemies that are rendered on the screen.<br>

Usage:

```c
/**
 * Do NOT use directly
 * Use `enemy_manager_init()` instead
*/
```



&nbsp;

---

&nbsp;



```c
int enemy_manager_init() {
	srand(time(NULL));

	EM = malloc(sizeof(struct enemy_manager) + sizeof(Enemy*) * MAX_ENEMIES);
	EM->size = 0;
	for (unsigned int i = 0; i < MAX_ENEMIES; ++i) {
		EM->live_enemies[i] = NULL;
	}
	
	return 0;
}
```

This initiates the enemy manager with default values.<br>
@return: '0' if successful (although there's actually no check for if anything goes wrong)<br>

Usage:

```c
struct enemy_manager* BM = NULL;
enemy_manager_init();
```



&nbsp;

---

&nbsp;



```c
SDL_FPoint calc_enemy_turn_angle(float x, float y) {
	SDL_Point player_pos = get_player_pos();
	
	float vector_x = player_pos.x - x;
	float vector_y = player_pos.y - y;

	float length = sqrtf(vector_x * vector_x + vector_y * vector_y);

	SDL_FPoint direction;
	if (length > 0) {
		direction.x = vector_x / length;
		direction.y = vector_y / length;
	}

	return direction;
}
```

This calculates the direction vectors of the enemies when spawned, which are aimed at the player position.<br>
@return: SDL_FPoint with members `x` and `y`'s vector rotated to the player position<br>

Usage:

```c
SDL_FPoint fp = calc_enemy_turn_angle();
```



&nbsp;

---

&nbsp;



```c
void create_enemy() {
	if (EM == NULL) {
		printf("NO ENEMY MANAGER. No enemy was created\n");
		return;
	}

	Enemy* new_enemy = malloc(sizeof(Enemy));
	new_enemy->shape.hex.radians = Asteroid.radians;
	new_enemy->health = ENEMY_HEALTH;

	float border = (rand() % 361) % 4;

	if (border == 0) {
		new_enemy->center_x = (rand() % WINDOW_WIDTH + 1);
		new_enemy->center_y = 0;
	} else if (border == 1) {
		new_enemy->center_x = WINDOW_WIDTH;
		new_enemy->center_y = (rand() % WINDOW_HEIGHT + 1);
	} else if (border == 2) {
		new_enemy->center_x = (rand() % WINDOW_WIDTH + 1);
		new_enemy->center_y = WINDOW_HEIGHT;
	} else {
		new_enemy->center_x = 0;
		new_enemy->center_y = (rand() % WINDOW_HEIGHT + 1);
	}
	
	new_enemy->shape.hex.x = new_enemy->center_x;
	new_enemy->shape.hex.y = new_enemy->center_y;

#define RAND_ADD_OR_SUBTRACT(coord, val) ((rand() %100) %2 == 0 \
		? coord + val \
		: coord - val)
	int rand_value = rand() %220;
	SDL_FPoint direction_vec = calc_enemy_turn_angle(RAND_ADD_OR_SUBTRACT(new_enemy->center_x, rand_value),
			RAND_ADD_OR_SUBTRACT(new_enemy->center_y, rand_value));
	new_enemy->direction_vec_x = direction_vec.x;
	new_enemy->direction_vec_y = direction_vec.y;

	for (unsigned int i = 0; i < MAX_ENEMIES; ++i) {
		if (EM->live_enemies[i] == NULL) {
			EM->live_enemies[i] = new_enemy;
			break;
		}
	}
}
```

This creates an enemy and adds it to the active enemy manager.<br>
<span style="background-color:red">!ATTENTION</span> This create 1 heap allocated pointer that must be freed before ending the program, by calling `free_all_enemies()`<br>
@param type: bullet type<br>

Usage:

```c
create_bullet(BASIC);
```



&nbsp;

---

&nbsp;



```c
void update_enemies(struct bullets_manager* BM) {
	for (unsigned int i = 0; i < MAX_ENEMIES; ++i) {
		if (EM->live_enemies[i] == NULL) {
			continue;
		}

		Enemy* enemy = EM->live_enemies[i];
		bool enemy_destroyed = false;

		for(unsigned int k = 0; k < MAX_BULLETS; ++k) {
			if (BM->live_bullets[k] == NULL) {
				continue;
			}

			float distance = sqrtf(
					powf(enemy->center_x - BM->live_bullets[k]->center_x, 2) + 
					powf(enemy->center_y - BM->live_bullets[k]->center_y, 2)
					);

			if (distance <= enemy->shape.hex.radians + 5) {
				free(enemy);
				EM->live_enemies[i] = NULL;
		
				free(BM->live_bullets[k]);
				BM->live_bullets[k] = NULL;

				enemy_destroyed = true;
				break;
			}
		}

		if (enemy_destroyed) {
			ship.score += 100;
			continue;
		}

		if (enemy->shape.hex.x < -200 ||
				enemy->shape.hex.x > WINDOW_WIDTH + 200 ||
				enemy->shape.hex.y < -200 ||
				enemy->shape.hex.y >= WINDOW_HEIGHT + 200) {
			free(EM->live_enemies[i]);
			EM->live_enemies[i] = NULL;
		} else {
			enemy->shape.hex.x += enemy->direction_vec_x * ENEMY_SPEED * delta_time;
			enemy->shape.hex.y += enemy->direction_vec_y * ENEMY_SPEED * delta_time;
			enemy->center_x = enemy->shape.hex.x;
			enemy->center_y = enemy->shape.hex.y;

			SDL_SetRenderDrawColor(renderer, 255, 255, 17, 255);
			S_RenderHex(renderer, &(enemy->shape.hex));
		}
	}
}
```

This moves all actives enemies on the screen one step ahead. If an enemy is outside the allowed area it will be removed from the enemy manager and free the allocated memory.<br>
@param bullets_manager: and active bullets manager of whose bullets should be used to check for a hit<br>

Usage:

```c
// inside game loop, for each frame:
update_enemies(&BM);
```



&nbsp;

---

&nbsp;



```c
int free_all_enemies() {
	unsigned int es = 0;
	for (unsigned int i = 0; i < MAX_ENEMIES; ++i) {
		free(EM->live_enemies[i]);
		EM->live_enemies[i] = NULL;
	}
	for (unsigned int i = 0; i < MAX_ENEMIES; ++i) {
		es += EM->live_enemies[i] != NULL;
	}

	free(EM);
	EM = NULL;

	printf("remaining dangling enemies: %u\n", es);
	return 0;
}
```

This frees all allocated enemy pointers from the enemy manager.<br>
@return: '0' if successful<br>

Usage:

```c
// before the program ends
free_all_enemies();
```



&nbsp;

---

&nbsp;



```c
struct enemy_manager* get_enemy_manager() {
	return EM;
}
```

This returns the active enemy manager.<br>
@return: active enemy manager<br>

