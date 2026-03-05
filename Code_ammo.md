# ammo documentation

## `ammo`

```c
#define MAX_BULLETS 128
```

Projectile pool limit.<br>



<br>---<br>



```c
typedef enum bullet_type{
	BASIC,
	EXPLOSIVE,
} Bullet_Type;
```

This provides multiple types of projectiles for different behaviour.<br>

Usage:

```c
Bullet_Type bt = BASIC;
```



<br>---<br>



```c
typedef struct bullet{
	Bullet_Type type;
	
	float center_x;
	float center_y;

	float direction_vec_x;
	float direction_vec_y;
	
	union {
		SDL_Vertex vert;
		SDL_FRect rect;
	} shape;
} Bullet;
```

This represents a single projectile.<br>
@member type: type of bullet<br>
@member center_x: center of the projectile on the X-axis<br>
@member center_y: center of the projectile on the Y-axis<br>
@member direction_vec_x: direction vector the projectile if moving to along the X-axis<br>
@member direction_vec_y: direction vector the projectile if moving to along the Y-axis<br>
@member shape: the shape a projectile can take the form of<br>

Usage:

```c
/**
 * Do NOT use directly
 * Use `create_bullet(Bullet_Type)` instead
*/
```



<br>---<br>



```c
struct bullets_manager {
	unsigned int size;
	unsigned int last_freed_index;
	Bullet* live_bullets[];
};
```

This represents a collection of current active projectiles, that are rendered on the screen.<br>
@member size: current size of the `live_bullets` array<br>
@member last_freed_index: stores the index of the last freed index of the `live_bullets` array for optimization (TODO, not yet implemented)<br>
@member live_bullets: array of pointers to Bullets that are rendered on the screen.<br>

Usage:

```c
/**
 * Do NOT use directly
 * Use `bullets_manager_init()` instead
*/
```



<br>---<br>



```c
int bullets_manager_init() {
	BM = malloc(sizeof(struct bullets_manager) + sizeof(Bullet*) * MAX_BULLETS);
	BM->size = 0;
	BM->last_freed_index = 0;
	for (unsigned int i = 0; i < MAX_BULLETS; ++i) {
		BM->live_bullets[i] = NULL;
	}

	return 0;
}
```

This initiates the bullet manager with default values.<br>
@return: '0' if successful (although there's actually no check for if anything goes wrong)<br>

Usage:

```c
struct bullets_manager* BM = NULL;
bullets_manager_init();
```



<br>---<br>



```c
SDL_FPoint calc_bullet_turn_angle() {
	float angle = get_player_rot();
	SDL_FPoint direction_vec = {
		.x = cosf(angle),
		.y = sinf(angle)
	};

	return direction_vec;
}
```

This calculates the direction vectors of the projectiles when spawned, which are aimed in the direction the player is facing.<br>
@return: SDL_FPoint with members `x` and `y`'s vector rotated to the player's viewing direction<br>

Usage:

```c
SDL_FPoint fp = calc_bullet_turn_angle();
```



<br>---<br>



```c
void create_bullet(Bullet_Type type) {
	if (BM == NULL) {
		printf("NO BULLET MANAGER. No bullet was created.\n");
		return;
	}

	SDL_Point player_pos = get_player_pos();
	SDL_FPoint direction_vec = calc_bullet_turn_angle();

	Bullet* new_bullet = malloc(sizeof(Bullet));
	new_bullet->type = type;
	new_bullet->direction_vec_x = direction_vec.x;
	new_bullet->direction_vec_y = direction_vec.y;

	if (type == BASIC) {
		new_bullet->shape.rect.h = Basic_shape.h;	
		new_bullet->shape.rect.w = Basic_shape.w;	
		new_bullet->shape.rect.x = player_pos.x - (Basic_shape.w / 2.0f);	
		new_bullet->shape.rect.y = player_pos.y - (Basic_shape.h / 2.0f);	
		new_bullet->center_x = player_pos.x;
		new_bullet->center_y = player_pos.y;

	} else if (type == EXPLOSIVE) {
		new_bullet->shape.rect.h = Expl_shape.h;	
		new_bullet->shape.rect.w = Expl_shape.w;	
		new_bullet->shape.rect.x = player_pos.x - (Expl_shape.w / 2.0f);	
		new_bullet->shape.rect.y = player_pos.y - (Expl_shape.h / 2.0f);	
		new_bullet->center_x = player_pos.x;
		new_bullet->center_y = player_pos.y;
	}

	for (unsigned int i = 0; i < MAX_BULLETS; ++i) {
		if (BM->live_bullets[i] == NULL) {
			BM->live_bullets[i] = new_bullet;
			break;
		} 
	}
	
}
```

This creates a projectile based on the provided type and adds it to the active bullet manager.<br>
<span style="background-color:red">!ATTENTION</span> This create 1 heap allocated pointer that must be freed before ending the program, by calling `free_all_bullets()`<br>
@param type: bullet type<br>

Usage:

```c
create_bullet(BASIC);
```



<br>---<br>



```c
void update_bullets() {
	for (unsigned int i = 0; i < MAX_BULLETS; ++i) {
		if (BM->live_bullets[i] == NULL)  {
			continue;
		}

		Bullet* bullet = BM->live_bullets[i];
		if (bullet->shape.rect.x < -20 ||
				bullet->shape.rect.x > WINDOW_WIDTH + 20 ||
				bullet->shape.rect.y < -20 ||
				bullet->shape.rect.y >= WINDOW_HEIGHT + 20) {
			free(BM->live_bullets[i]);
			BM->live_bullets[i] = NULL;
			ship.score -= 50;

		} else {
			if (bullet->type == BASIC) {
				bullet->shape.rect.x += bullet->direction_vec_x * MOVEMENT_SPEED * delta_time * 2.0f;
				bullet->shape.rect.y += bullet->direction_vec_y * MOVEMENT_SPEED * delta_time * 2.0f;
				bullet->center_x = bullet->shape.rect.x + (bullet->shape.rect.w / 2);
				bullet->center_y = bullet->shape.rect.y - (bullet->shape.rect.h / 2);

				SDL_SetRenderDrawColor(renderer, 0, 255, 0, 255);
				SDL_RenderRect(renderer, &(bullet->shape.rect));

			} else if (bullet->type == EXPLOSIVE) {
				bullet->shape.rect.x += bullet->direction_vec_x * MOVEMENT_SPEED * delta_time;
				bullet->shape.rect.y += bullet->direction_vec_y * MOVEMENT_SPEED * delta_time;
				bullet->center_x = bullet->shape.rect.x + (bullet->shape.rect.w / 2);
				bullet->center_y = bullet->shape.rect.y - (bullet->shape.rect.h / 2);

				SDL_SetRenderDrawColor(renderer, 0, 0, 255, 255);
				SDL_RenderRect(renderer, &(bullet->shape.rect));
			}
		}
	}
}
```

This moves all actives projectiles on the screen one step ahead. If a projectile is outside the allowed area it will be removed from the bullet manager and free the allocated memory.<br>

Usage:

```c
// inside game loop, for each frame:
update_bullets();
```



<br>---<br>



```c
int free_all_bullets() {
	unsigned int bs = 0;
	for (unsigned int i = 0; i < MAX_BULLETS; ++i) {
		free(BM->live_bullets[i]);
		BM->live_bullets[i] = NULL;
	}
	for (unsigned int i = 0; i < MAX_BULLETS; ++i) {
		bs += BM->live_bullets[i] != NULL;
	}

	free(BM);
	BM = NULL;

	printf("remaining dangling bullets: %u\n", bs);
	return 0;
}
```

This frees all allocated bullet pointers from the bullet manager.<br>
@return: '0' if successful<br>

Usage:

```c
// before the program ends
free_all_bullets();
```



<br>---<br>



```c
struct bullets_manager* get_bullets_manager() {
	return BM;
}
```

This returns the active bullet manager.<br>
@return: active bullet manager<br>

