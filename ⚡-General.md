# ⚡ General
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

## CMND_GET_CHARA_HANDLE
This function stores the player character.

### Code
```squirrel
local hArionL = CMND_GET_CHARA_HANDLE(GET_HANDLE_TYPE_CTRL_PC);
```

## CreateEvLowMdlForNumber
This function creates a npc character for the overworld.

### Information
* memory_string = a string of hex values used to store the data in (example: "\x0083g\x0083L\x0083kwD")
* character_number = the shirt number on the kit
* uniform = the kit used

### Code
```squirrel
local Var = CreateEvLowMdlForNumber([memory_string], [character_number], [uniform]);
```

## ResetEvLowMdlForCharaPlayer
This function assigns an uniform to the npc character.

### Code
```squirrel
local Arion = ResetEvLowMdlForCharaPlayer(1);
```

## StandEventCharaFadeWait
This function fades the character in or out with a value.

### Code
```squirrel
StandEventCharaFadeWait(Arion, 1.0);
```

## CMND_SET_ENABLE
This function enables/disables the character on the map.

### Information
* character_variable = the variable of the created npc/player
* character_status = a boolean value to enable/disable the character (true: enable / false: disable)

### Code
```squirrel
CMND_SET_ENABLE([character_variable], [character_status]);
```

## SetCharaPosAndMotName
This function positions the npc character on the map and assigns a standard motion.

### Information
* character_variable = the variable of the character
* x_position = the x position on the map (example: -6.0)
* z_position = the z position on the map (example: 0.30000001)
* y_position = the y position on the map (example: -43.299999)
* direction_degree = the direction value of the character (example: 180)
* motion = The standard motion used for the character (example: "\x0097\x00a7\x0082\x00bf01")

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
* phase_number = the number for a specific phase (example: 10010010)
* phase_status = the status of the phase (true: activated / false: finished)

### Code
```squirrel
SetGameSubPhase([phase_number], [phase_status]);
```

## Play Movie
This function plays a cutscene video.

### Information
* scene_script = the script file of the scene playing (example: "scene06")
* scene_audio = the audio used for the scene playing (example: "a4m04a")

### Code
```squirrel
PlayMovie([scene_script], [scene_audio], false, false, false, EV_MOVIE_FADE_IN);
```

## Chapter Title Call
This function activates the chapter title screen.

```squirrel
ChapterTitleCall("01");
```

## Create Speech
This function runs a dialogue line.

### Information
* speech_script = the dialogue file used (example: "ev100")

### Code
```squirrel
CreateSpeech([speech_script]);
```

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
ReserveMapJump([map_warp], [
		[x_position],
		[z_position],
		[y_position],
		[direction_degree]
	]);
```

## RunGetItem
This function gives an item to the player.

### Information
* item_number = the item number (example: "ssa0100")
* item_quantiy = the amount

### Code
```squirrel
RunGetItem([item_number], [item_quantity]);
```

## CamCtrlInit
This function initializes the camera.

### Code
```squirrel
local hCam = CMND_GET_ACT_CAMERA();
CamCtrlInit(hCam);
```

## CamCtrlSetPosRef
This function positions the camera for the scene.

### Information
* camera_variable = the variable of the initialized camera
* x_position = the x position of the camera
* z_position = the z position of the camera
* y_position = the y position of the camera
* x_ref = the x ref of the camera
* z_ref = the z ref of the camera
* y_ref = the y ref of the camera

### Code
```squirrel
CamCtrlSetPosRef([camera_variable], [
		[x_position],
		[z_position],
		[y_position],
		[x_ref],
		[z_ref],
		[y_ref]
	]);
```