# Controller documentation

## `controller`

```c
void turn_the_thing(float* mouse_x, float* mouse_y) {
	Mouse_x = *mouse_x;
	Mouse_y = *mouse_y;

	float vector_x = Mouse_x - ship.center_x;
	float vector_y = Mouse_y - ship.center_y;

	Player_rotation_angle = atan2f(vector_y, vector_x);
	for (int i = 0; i < 3; ++i) {
		float x = ship.reference_shape[i].position.x - ship.center_x;
		float y = ship.reference_shape[i].position.y - ship.center_y;

		float x_rotated = x * cos(Player_rotation_angle) - y * sin(Player_rotation_angle);
		float y_rotated = x * sin(Player_rotation_angle) + y * cos(Player_rotation_angle);

		ship.shape[i].position.x = x_rotated + ship.center_x;
		ship.shape[i].position.y = y_rotated + ship.center_y;
	}
}
```

This calculates the turning vector for the player.<br>
@param mouse_x: current mouse X position<br>
@param mouse_y: current mouse Y position<br>

Usage:

```c
turn_the_thing(mouse_x, mouse_y);
```



<br>---<br>



```c
void move_ship_up() {
	ship.center_y = (ship.reference_shape[0].position.y +ship.reference_shape[1].position.y +ship.reference_shape[2].position.y) / 3;
	
	if (ship.center_y - MOVEMENT_SPEED * delta_time > 0) {
		ship.shape[0].position.y -= MOVEMENT_SPEED * delta_time;
		ship.shape[1].position.y -= MOVEMENT_SPEED * delta_time;
		ship.shape[2].position.y -= MOVEMENT_SPEED * delta_time;

		ship.reference_shape[0].position.y -= MOVEMENT_SPEED * delta_time;
		ship.reference_shape[1].position.y -= MOVEMENT_SPEED * delta_time;
		ship.reference_shape[2].position.y -= MOVEMENT_SPEED * delta_time;
	}
}
```

This moves the player on the Y axis in negative direction.<br>

Usage:

```c
move_ship_up();
```



<br>---<br>



```c
void move_ship_left() {
	ship.center_x = (ship.reference_shape[0].position.x +ship.reference_shape[1].position.x +ship.reference_shape[2].position.x) / 3;

	if (ship.center_x - MOVEMENT_SPEED * delta_time > 0) {
		ship.shape[0].position.x -= MOVEMENT_SPEED * delta_time;
		ship.shape[1].position.x -= MOVEMENT_SPEED * delta_time;
		ship.shape[2].position.x -= MOVEMENT_SPEED * delta_time;

		ship.reference_shape[0].position.x -= MOVEMENT_SPEED * delta_time;
		ship.reference_shape[1].position.x -= MOVEMENT_SPEED * delta_time;
		ship.reference_shape[2].position.x -= MOVEMENT_SPEED * delta_time;
	}
}
```

This moves the palyerr on the X axis in negative direction.<br>

Usage:

```c
move_ship_left();
```



<br>---<br>



```c
void move_ship_down() {
	ship.center_y = (ship.reference_shape[0].position.y +ship.reference_shape[1].position.y +ship.reference_shape[2].position.y) / 3;

	if (ship.center_y + MOVEMENT_SPEED * delta_time < WINDOW_HEIGHT) {
		ship.shape[0].position.y += MOVEMENT_SPEED * delta_time;
		ship.shape[1].position.y += MOVEMENT_SPEED * delta_time;
		ship.shape[2].position.y += MOVEMENT_SPEED * delta_time;

		ship.reference_shape[0].position.y += MOVEMENT_SPEED * delta_time;
		ship.reference_shape[1].position.y += MOVEMENT_SPEED * delta_time;
		ship.reference_shape[2].position.y += MOVEMENT_SPEED * delta_time;
	}
}
```

This moves the player on the Y axis in positive direction.<br>

Usage:

```c
move_ship_down();
```



<br>---<br>



```c
void move_ship_right() {
	ship.center_x = (ship.reference_shape[0].position.x +ship.reference_shape[1].position.x +ship.reference_shape[2].position.x) / 3;

	if (ship.center_x + MOVEMENT_SPEED * delta_time < WINDOW_WIDTH) {
		ship.shape[0].position.x += MOVEMENT_SPEED * delta_time;
		ship.shape[1].position.x += MOVEMENT_SPEED * delta_time;
		ship.shape[2].position.x += MOVEMENT_SPEED * delta_time;
		
		ship.reference_shape[0].position.x += MOVEMENT_SPEED * delta_time;
		ship.reference_shape[1].position.x += MOVEMENT_SPEED * delta_time;
		ship.reference_shape[2].position.x += MOVEMENT_SPEED * delta_time;
	}
}
```

This moves the player on the X axis in positive direction.<br>

Usage:

```c
move_ship_right();
```



<br>---<br>



```c
void set_key_active(unsigned int key) {
	map_uint_bool_set_value(&key_state, key, true);
}
```

Wrapper for the map to set a key as active when pressed.<br>
@param key: SDLK keyboard scan code<br>

Usage:

```c
set_key_active(SDLK_W);
```



<br>---<br>



```c
void set_key_inactive(unsigned int key) {
	map_uint_bool_set_value(&key_state, key, false);
}
```

Wrapper for the map to set a key as inactive when released.<br>
@param key: SDLK keyboard scan code<br>

Usage:

```c
set_key_inactive(SDLK_W);
```



<br>---<br>



```c
bool is_key_active(unsigned int key) {
	return map_uint_bool_get_value(&key_state, key);
}
```

Returns if a certain SDLK key is pressed.<br>
@param key: SDLK keyboard scan code<br>
@return: TRUE is key is currently pressed<br>

Usage:

```c
is_key_active(SDLK_W);
```



<br>---<br>



```c
void flush_keystate() {
	for (int i = 0; i < key_state->size; ++i) {
		map_uint_bool_set_value(&key_state, key_state->struct_uint_bool[i].key, false);
	}
}
```

This sets all keys inside the map to FALSE.<br>

Usage:

```c
flush_keystate();
```



<br>---<br>



```c
void flush_mousepos() {
	Mouse_x = WINDOW_WIDTH / 2.0f;
	Mouse_y = WINDOW_HEIGHT / 2.0f;
}
```

This sets the mouse position to the default mouse position on the screen.<br>

Usage:

```c
flush_mousepos();
```



<br>---<br>



```c
void flush_playerpos() {
   ship.center_x = WINDOW_WIDTH / 2.0f;;
   ship.center_y = WINDOW_HEIGHT / 2.0f;;
}
```

This resets the player position to the default position on the screen.<br>

Usage:

```c
flush_playerpos();
```

