# Controller documentation

## `controller`

```c
extern struct map_uint_bool key_state[];
```

This creates a map of SDLK_x keys and their active status if the corresponsing key is pressed at the moment.<br>

---

```c
extern float Center_x;
```

Center-X of the player object.

---

```c
extern float Center_y;
```

Center-Y of the player object.

---

```c
void turn_the_thing(float* x, float* y);
```

This calculates the angle the player is supposed to be turned to, by using the mouse position as the target.<br>
@param x: the x-position of the mouse<br>
@param y: the y-position of the mouse<br>

---

```c
void move_ship_up();
```

This calculates the new position of the player object for moving up.

---

```c
void move_ship_left();
```

This calculates the new position of the player object for moving left.

---

```c
void move_ship_down();
```

This calculates the new position of the player object for moving down.

---

```c
void move_ship_right();
```

This calculates the new position of the player object for moving right.

---

```c
void set_key_active(unsigned int key);
```

This sets a key of the `key_state[]` as active.<br>
@param key: the SDLK_x key

---

```c
void set_key_inactive(unsigned int key);
```

This sets a key of the `key_state[]` as inactive.<br>
@param key: the SDLK_x key

---

```c
bool is_key_active(unsigned int key);
```

This checks if a specific key is currently set as active.<br>
@param key: the SDLK_x key<br>
@return TRUE if key is active

---

```c
void flush_keystate();
```

This sets all keys in `key_state[]` as inactive.

---

```c
void flush_mousepos();
```

This sets the variable that holds the mouse position to the starting position (does NOT affect the actual position of the mouse).

---

```c
void flush_playerpos();
```

This sets the variable that holds the player position to the starting position.

