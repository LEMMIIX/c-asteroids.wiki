# S_shapes documentation

## `S_shapes`

```c
typedef struct S_Hex {
	float x;
	float y;
	float radians;
} S_Hex;
```

This imitates the SDL3 geometry structs with similary named members.<br>
@member x: X-position coordinate of the hex<br>
@member y: Y-position coordinate of the hex<br>
@member radians: size of the hex as radians<br>

---

```c
bool S_RenderHex(SDL_Renderer* renderer, S_Hex* hex);
```

This imitates the SDL3 gemoetry rendering logic from SDL_Rect by calculating the angles of each vertex and drawing it to the screen.<br>
@param renderer: renderer the object is drawn on<br>
@param hex: the object that is supposed to be rendered<br>


