# c_map documentation

## `c_map`

```c
struct map_uint_bool {
	unsigned int key;
	bool active;
};
```

This struct provides the basic members to create a key-value map.<br>
@member key: the identifier of the map (which is actually not properly implemented as a traditional "map". This is actually more of a set with value pairs)
@member active: either TRUE or FALSE value
