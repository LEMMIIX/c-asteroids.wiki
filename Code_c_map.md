# c_map documentation

## `c_map`

```c
struct struct_uint_bool {
	unsigned int key;
	bool active;
};
```

This struct provides the basic members to create a key-value map.<br>
@member key: the identifier of the map<br>
@member active: either TRUE or FALSE value<br>

Usage:

```c
/**
 * Do NOT use this directly
 * This is used inside `map_uint_bool`
*/
```



<br>---<br>



```c
struct map_uint_bool {
	int size;
	struct struct_uint_bool struct_uint_bool[];
};
```

This struct represents a map for `<uint,bool>` values.<br>
@member size: current size of the map<br>
@member struct_uint_bool[]: array of `<uint,bool>` values<br>

Usage:

```c
/**
 * Do NOT use this directly
 * Use get and set functions instead
*/
```



<br>---<br>



```c
int map_uint_bool_add(struct map_uint_bool** map, unsigned int key) {
	bool key_contained = false;

	for (int i = 0; i < (*map)->size && !key_contained; ++i) {
		key_contained = (*map)->struct_uint_bool[i].key == key;
	}

	if (!key_contained) {
		struct map_uint_bool* tmp = *map;
		int new_size = (*map)->size +1;
		*map = realloc(*map,
				sizeof(struct map_uint_bool) + new_size * sizeof(struct struct_uint_bool));
		if (*map == NULL) {
			*map = tmp;
			return 1;
		} else {
			(*map)->size = new_size;
			(*map)->struct_uint_bool[new_size - 1].key = key;
			(*map)->struct_uint_bool[new_size - 1].active = false;
		}
	}

	return 0;
}
```

This adds a new key to the `<uint,bool>` map and sets bool to FALSE.<br>
@param map: map to which the new key should be added<br>
@param key: SDLK keyboard scan code<br>
@return: '0' if succesful

Usage:

```c
map_uint_bool_add(&map, SDLK_W);
```



<br>---<br>



```c
int map_uint_bool_remove(struct map_uint_bool** map, unsigned int key) {
	bool key_contained = false;
	int key_idx = 0;

	while (key_idx < (*map)->size && !key_contained) {
		key_contained = (*map)->struct_uint_bool[key_idx].key == key;
		++key_idx;
	}

	if (key_contained) {
		for (int i = key_idx; i < (*map)->size; ++i) {
			(*map)->struct_uint_bool[i - 1].key = (*map)->struct_uint_bool[i].key;
			(*map)->struct_uint_bool[i - 1].active = (*map)->struct_uint_bool[i].active;
			*map = realloc(*map,
					sizeof(struct map_uint_bool) + ((*map)->size - 1) * sizeof(struct struct_uint_bool));
		}
	}

	return 0;
}
```

This removes a new key from the `<uint,bool>` map.<br>
@param map: map from which the key should be removed<br>
@param key: SDLK keyboard scan code<br>
@return: '0' if succesful

Usage:

```c
map_uint_bool_remove(&map, SDLK_W);
```



<br>---<br>



```c
bool map_uint_bool_get_value(struct map_uint_bool** map, unsigned int key) {
	bool key_contained = false;
	bool value = false;

	for (int i = 0; i < (*map)->size && !key_contained; ++i) {
		key_contained = (*map)->struct_uint_bool[i].key == key;

		if (key_contained) {
			value = (*map)->struct_uint_bool[i].active;
		}
	}

	return value;
}
```

This gets the bool value of the passed key.<br>
@param map: map from which the vallue should be returned<br>
@param key: SDLK keyboard scan code<br>
@return: bool value of the key<br>

Usage:

```c
map_uint_bool_get_value(&map, SDLK_W);
```



<br>---<br>



```c
int map_uint_bool_set_value(struct map_uint_bool** map, unsigned int key, bool active) {
	bool key_contained = false;

	for (int i = 0; i < (*map)->size && !key_contained; ++i) {
		key_contained = (*map)->struct_uint_bool[i].key == key;

		if (key_contained) {
			(*map)->struct_uint_bool[i].active = active;
		}
	}

	return 0;
}
```

This sets the active value for a specified key.<br>
@param map: map that should be changed<br>
@param key: SDLK keyboard scan code<br>
@param active: TRUE or FALSE if the key is active or not<br>

Usage:

```c
map_uint_bool_set_value(&map, SDLK_W, TRUE);
```



<br>---<br>



```c
void free_map_uint_bool(struct map_uint_bool** map) {
	free(*map);
	*map = NULL;
}
```

This removes all values from the map.<br>
@param map: map whose key/values should be removed<br>

Usage:

```c
free_map_uint_bool(&map);
```

