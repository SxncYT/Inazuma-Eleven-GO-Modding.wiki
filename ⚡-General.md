# ⚡ Battle
This page shows a summary about code functions used in general.

## Wait Frame
This function allows you to wait for some frames.

### Code
```squirrel
WaitFrame(30);
```

## Wait Loading
This function allows you to wait for an object to load (image/character).

### Information
variable_name = the variable name of the image/character

### Code
```squirrel
WaitLoading([variable_name]);
```

## CreateEvLowMdlForNumber
This function creates a npc character for the overworld.

### Information
memory_string = a string of hex values used to store the data in (example: "\x0083g\x0083L\x0083kwD")
character_number = the shirt number on the kit
uniform = the kit used

### Code
```squirrel
local Var = CreateEvLowMdlForNumber([memory_string], [character_number], [uniform]);
```

## SetCharaPosAndMotName
This function positions the npc character on the map and assigns a standard motion.

### Information
character_variable = the variable of the character
x_position = the x position on the map (example: -6.0)
z_position = the z position on the map (example: 0.30000001)
y_position = the y position on the map (example: -43.299999)
direction_degree = the direction value of the character (example: 180)
motion = The standard motion used for the character (example: "\x0097\x00a7\x0082\x00bf01")

### Code
```squirrel
SetCharaPosAndMotName([character_variable], [
		[x_position],
		[z_position],
		[y_position],
		[direction_degree]
	], [motion]);
```

## SetGameSubPhase
This function shows the new task.

### Information
phase_number = the number for a specific phase (example: 10010010)
phase_status = the status of the phase (true: activated / false: finished)

### Code
```squirrel
SetGameSubPhase([phase_number], [phase_status]);
```

## Play Movie
This function plays a cutscene video.

### Information

### Code
```squirrel
PlayMovie("scene06", "a4m04a", false, false, false, EV_MOVIE_FADE_IN);
```