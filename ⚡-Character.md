# ⚡ Character
This page shows a summary about code functions related to characters.

## CMND_GET_CHARA_HANDLE
This function stores the player character.

### Information
* character_type = the player or npc (player: GET_HANDLE_TYPE_CTRL_PC / npc: GET_HANDLE_TYPE_NPC)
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
* param_1 = optional boolean to enable the gloves?
* param_2 = optional boolean to enable the gloves?

### Code
```squirrel
local Var = CreateEvLowMdlForNumber(memory_string, uniform_number, uniform_id, param_1, param_2);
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

## SetHiMdlPosAndMotID
This function displays the 3D dialogue scene.

### Information
* character_variable = character variable (example: hDavy)
* character_position = EV_CHARA_POS_RIGHT / EV_CHARA_POS_LEFT
* pose_id = refer to table num
* mouth_texture = refer to character texture
* eyes_texture = refer to character texture
* character_id = character number (example: "cp0150")

### Code
```squirrel
SetHiMdlPosAndMotID(character_variable, character_position, [
		pose_id,
		mouth_texture,
		eyes_texture
	], character_id);
```

| Num | Name | Preview |
|-----|------|---------|
| 11  |      | <img src="https://github.com/user-attachments/assets/fb230778-6bd0-4d95-8dfe-6a396604a1bd" alt="11" width="394"> |
| 12  |      | <img src="https://github.com/user-attachments/assets/e539fdf0-efb2-490d-9027-674db79dee02" alt="12" width="394"> |
| 13  |      | <img src="https://github.com/user-attachments/assets/ede36bf6-5b2b-4385-b064-cb5d66a2ad45" alt="13" width="394"> |
| 14  |      | <img src="https://github.com/user-attachments/assets/1820d42d-7670-48e7-8d68-6dd2c3ede397" alt="14" width="394"> |
| 15  |      | <img src="https://github.com/user-attachments/assets/9bba70a9-8b0c-4839-926a-0fdc13e7ad1f" alt="15" width="394"> |
| 16  |      | <img src="https://github.com/user-attachments/assets/16eb4fe9-9a7f-463d-88fc-d26b597bc9b2" alt="16" width="394"> |
| 17  |      | <img src="https://github.com/user-attachments/assets/558ab281-94c1-4d53-a1d3-7c0284211b32" alt="17" width="394"> |
| 18  |      | <img src="https://github.com/user-attachments/assets/1d06f725-ddde-485a-828e-7f6f04c1d60b" alt="18" width="394"> |
| 19  |      | <img src="https://github.com/user-attachments/assets/dd79e96d-b55e-47d9-b708-ea1a87be0ef1" alt="19" width="394"> |
| 21  |      | <img src="https://github.com/user-attachments/assets/588a5226-c09b-4482-8f38-4e0b4944640b" alt="21" width="394"> |
| 22  |      | <img src="https://github.com/user-attachments/assets/8d913c6c-91b2-40c3-b986-34305d0e7b1e" alt="22" width="394"> |
| 23  |      | <img src="https://github.com/user-attachments/assets/5b6a7bae-6764-49c3-bc02-e6f90a4084ec" alt="23" width="394"> |
| 24  |      | <img src="https://github.com/user-attachments/assets/11a76bb0-209b-4ad2-b91b-702ab38c2a2f" alt="24" width="394"> |
| 29  |      | <img src="https://github.com/user-attachments/assets/e3c67739-b783-48d1-926a-d920093d57ab" alt="29" width="394"> |
| 31  |      | <img src="https://github.com/user-attachments/assets/072be3e5-7c67-4ceb-a2cd-2ca149d6261c" alt="31" width="394"> |
| 32  |      | <img src="https://github.com/user-attachments/assets/48db49b6-defc-4419-93c8-ccc6ac7c1252" alt="32" width="394"> |
| 33  |      | <img src="https://github.com/user-attachments/assets/c4d9c589-7837-4938-966e-2a004063704f" alt="33" width="394"> |
| 34  |      | <img src="https://github.com/user-attachments/assets/e6017012-f39e-46b0-9a40-dde70300c0e7" alt="34" width="394"> |
| 39  |      | <img src="https://github.com/user-attachments/assets/112a4c08-178a-4859-965e-7184adfb4d7c" alt="39" width="394"> |
| 41  |      | <img src="https://github.com/user-attachments/assets/5e33a0d7-ff7b-476c-b0b4-16c41d85c28d" alt="41" width="394"> |
| 42  |      | <img src="https://github.com/user-attachments/assets/b6c1da19-2546-4997-bda7-ccb4299b22c6" alt="42" width="394"> |
| 43  |      | <img src="https://github.com/user-attachments/assets/fda3ac8b-7ea3-403b-a6c1-2265c924e090" alt="43" width="394"> |
| 44  |      | <img src="https://github.com/user-attachments/assets/b718bc18-6759-41f0-8746-68b94b3eca9d" alt="44" width="394"> |
| 49  |      | <img src="https://github.com/user-attachments/assets/d95e5ea4-e271-4fbc-a7a7-509b0449aeba" alt="49" width="394"> |
| 51  |      | <img src="https://github.com/user-attachments/assets/dcd7e012-8b30-4e6d-a8e4-7f431328e71c" alt="51" width="394"> |
| 52  |      | <img src="https://github.com/user-attachments/assets/35dbf1cc-eee2-4698-9d82-59adc61d98b7" alt="52" width="394"> |
| 53  |      | <img src="https://github.com/user-attachments/assets/65d9040a-40db-4c18-a9e4-9584fa538a41" alt="53" width="394"> |
| 54  |      | <img src="https://github.com/user-attachments/assets/e2f518de-0d22-418b-afa2-a87bd87fb831" alt="54" width="394"> |
| 59  |      | <img src="https://github.com/user-attachments/assets/b4c241d4-bbdb-4868-b0cd-827e00546caf" alt="59" width="394"> |
| 61  |      | <img src="https://github.com/user-attachments/assets/27857752-aaf8-4aa4-9f82-64115a9931ca" alt="61" width="394"> |
| 62  |      | <img src="https://github.com/user-attachments/assets/9d7b9544-1ba4-4eda-ab83-37b2a9d7471f" alt="62" width="394"> |
| 63  |      | <img src="https://github.com/user-attachments/assets/407b035e-2f84-4865-af6a-e36d91d5239b" alt="63" width="394"> |
| 64  |      | <img src="https://github.com/user-attachments/assets/e79e0d57-469e-4b09-be91-faf03ca67538" alt="64" width="394"> |
| 69  |      | <img src="https://github.com/user-attachments/assets/4b0f2dc3-ea9e-48e9-9667-4722c6ebefd2" alt="69" width="394"> |
| 71  |      | <img src="https://github.com/user-attachments/assets/d021a010-643a-4112-b99e-51de0ddc6b06" alt="71" width="394"> |
| 72  |      | <img src="https://github.com/user-attachments/assets/c02c082c-2416-4515-9475-5d7c8c76ed9c" alt="72" width="394"> |
| 73  |      | <img src="https://github.com/user-attachments/assets/1f1e52d5-a150-4922-a426-b54dfc715864" alt="73" width="394"> |
| 74  |      | <img src="https://github.com/user-attachments/assets/248b3294-d835-4a9a-a771-4f546dfebe5b" alt="74" width="394"> |
| 75  |      | <img src="https://github.com/user-attachments/assets/240fdb81-6a40-4596-a933-af12c43b893c" alt="75" width="394"> |
| 76  |      | <img src="https://github.com/user-attachments/assets/572349cf-94a6-4f80-b167-2f8621fcba41" alt="76" width="394"> |
| 77  |      | <img src="https://github.com/user-attachments/assets/3f5b7bb9-d2ae-4124-809c-03511ad149cf" alt="77" width="394"> |
| 78  |      | <img src="https://github.com/user-attachments/assets/d5c1f356-3c20-44f1-a683-0a2e4a64fbee" alt="78" width="394"> |
| 79  |      | <img src="https://github.com/user-attachments/assets/d67a8e33-6996-4599-afbc-a2f6331e4132" alt="79" width="394"> |
| 81  |      | <img src="https://github.com/user-attachments/assets/de5fda02-e8d4-4d21-b2d9-97fb94676193" alt="81" width="394"> |
| 89  |      | <img src="https://github.com/user-attachments/assets/13efb255-b874-46c6-a23f-ce7c529ae7b2" alt="89" width="394"> |
| 91  |      | <img src="https://github.com/user-attachments/assets/4a09293b-2e5a-42d7-adb4-81a31cd272d1" alt="91" width="394"> |
| 92  |      | <img src="https://github.com/user-attachments/assets/756fb29f-326e-4df8-b284-561b293a25fb" alt="92" width="394"> |
| 93  |      | <img src="https://github.com/user-attachments/assets/53c36b03-67a8-4469-abfc-6667eb1957c7" alt="93" width="394"> |
| 95  |      | <img src="https://github.com/user-attachments/assets/b935167d-166d-4c46-b2d6-70454afd050e" alt="95" width="394"> |
| 96  |      | <img src="https://github.com/user-attachments/assets/38d123a0-6dc2-453c-9402-b0cd86869575" alt="96" width="394"> |
| 98  |      | <img src="https://github.com/user-attachments/assets/9a97d2a0-d90d-444e-bd6b-5d387a65335d" alt="98" width="394"> |
| 99  |      | <img src="https://github.com/user-attachments/assets/688b1c9c-f82d-40e8-bf47-a583cd52145c" alt="99" width="394"> |

## CMND_SET_DIRECTOR
This function sets the player team's coach.

### Code
```squirrel
CMND_SET_DIRECTOR("iim0002");
```