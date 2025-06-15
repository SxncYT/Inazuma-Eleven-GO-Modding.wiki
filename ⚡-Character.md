# ⚡ Character
This page shows a summary about code functions related to characters.

## CMND_GET_CHARA_HANDLE
This function stores the player character.

### Information
* character_type = the player or npc. (player: GET_HANDLE_TYPE_CTRL_PC / npc: GET_HANDLE_TYPE_NPC)
* character_id = the npc id (only use this parameter when the handle is a npc)

### Code
```squirrel
local hArionL = CMND_GET_CHARA_HANDLE(character_type, character_id);
```

## CreateEvLowMdlForNumber
This function creates a character for the overworld.

### Information
* memory_string = a string of hex values used to store the data in (example: "\x0083g\x0083L\x0083kwD")
* uniform_number = the shirt number on the uniform
* uniform_id = the uniform used

### Code
```squirrel
local Var = CreateEvLowMdlForNumber(memory_string, uniform_number, uniform_id);
```

## ResetEvLowMdlForCharaPlayer
This function assigns an uniform to the character.

### Code
```squirrel
local Arion = ResetEvLowMdlForCharaPlayer(1);
```

## CreateEvLowMdlForCharaNo_NPCOnly
This functions creates a npc character for the overworld.

### Information
* memory_string = a string of hex values used to store the data in (example: "\x0083g\x0083L\x0083kwD")
* character_id = the npc's character number

### Code
```squirrel
CreateEvLowMdlForCharaNo_NPCOnly(memory_string, character_id)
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
CMND_SET_ENABLE(character_variable, character_status);
```

## SetCharaPosAndMotName
This function positions the npc character on the map and assigns a standard motion.

### Information
* character_variable = the variable of the character
* x_position = the x position on the map (example: -6.0)
* z_position = the z position on the map (example: 0.30000001)
* y_position = the y position on the map (example: -43.299999)
* direction_degree = the direction value of the character (example: 180)
* motion_name = The standard motion used for the character (example: "\x0097\x00a7\x0082\x00bf01")

### Code
```squirrel
SetCharaPosAndMotName(character_variable, [
		x_position,
		z_position,
		y_position,
		direction_degree
	], motion_name);
```

## CMND_DELETE_CHARA
This function deletes a character from the scene.

### Code
```squirrel
CMND_DELETE_CHARA(hChar)
```

## CMND_DELETE_GUEST_CHARA
This function deletes a guest character from the scene.

### Code
```squirrel
CMND_DELETE_GUEST_CHARA(hChar)
```

## WaitLoading
This function waits until an object finished loading.

### Code
```squirrel
WaitLoading(hModel)
```

## CMND_CHR_POS_VAL_IS_MOVING
This function checks whether the character is still moving.

### Code
```squirrel
CMND_CHR_POS_VAL_IS_MOVING(hChar)
```

## CMND_CHR_TURN_AUTO_TRG
This functions auto-turns a character towards another object.

### Information
* character_variable = the character variable
* target_variable = the targeted character/object variable
* flag = ???
* speed = the speed of the auto-turn

### Code
```squirrel
CMND_CHR_TURN_AUTO_TRG(character_variable, target_variable, flag, speed)
```