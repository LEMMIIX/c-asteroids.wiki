# Common documentation

## `common`

```c
#define WINDOW_WIDTH 800
```

Definition for the window width.



<br>---<br>



```c
#define WINDOW_HEIGHT 600
```

Definition for the window height.



<br>---<br>



```c
#define FONT "terminal-f4.ttf"
```

Definition for the font that is used.



<br>---<br>



```c
#define MOVEMENT_SPEED 200.0f
```

Definition for the speed at which all moving objects are orienting themselves around.



<br>---<br>



```c
extern float delta_time;
```

Definition for the [delta time][1] that is used by all moving objects to be consistent at each framerate.



<br>---<br>



```c
extern SDL_Renderer* renderer;
```

Definition for the renderer that is used to draw objects on.



<br>---<br>



```c
extern SDL_Window* window;
```

Definition for the window that is being created for the game.



<br>---<br>



```c
SDL_Point get_player_pos();
```

This makes the player position available globally.<br>
@return An SDL_Point with X and Y coordinate of the player centroid



<br>---<br>



```c
SDL_Point get_mouse_pos();
```

This makes the mouse position available globally.<br>
@return An SDL_Point with X and Y coordinate of the mouse tip



<br>---<br>



```c
float get_player_rot();
```

This makes the player rotation available globally.<br>
@return the current rotation of the player, relative to the normal facing direction (right) as radians



<br>---<br>



```c
typedef enum gamestate {
	RUNNING,
	PAUSED,
	GAME_OVER,
	QUIT,
} Game_state;
```

This enum lists all available modes the game can be in.


  [1]: https://dev.to/dsaghliani/understanding-delta-time-in-games-3olf
