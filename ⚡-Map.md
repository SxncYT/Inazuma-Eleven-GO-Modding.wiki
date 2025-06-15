# ⚡ Map
This page shows a summary about code functions related to the map.

## ReserveMapJump
This function warps the player to another position and/or map.

### Information
* map_warp = the map the player warps to (example: "mr02b02")
* x_position = the x position the player warps to (example: 115.7)
* z_position = the z position the player warps to (example: 30.299999)
* y_position = the y position the player warps to (example: -233.7)
* direction_degree = the direction the player faces to (example: 180)

### Code
```squirrel
ReserveMapJump(map_warp, [
		x_position,
		z_position,
		y_position,
		direction_degree
	]);
```

## CMND_CREATE_MAP
This function creates a map.

### Code
```squirrel
CMND_CREATE_MAP(mapId)
```

## CMND_DELETE_MAP
This function deletes the current overworld map.

### Code
```squirrel
CMND_DELETE_MAP()
```

## CMND_ENABLE_MAP_LIGHT
This function enables/disables the map lighting.

### Code
```squirrel
CMND_ENABLE_MAP_LIGHT(bool)
```