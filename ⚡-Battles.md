# ⚡ Battle
This page shows a summary about code functions related to battles/matches.

## EncountEffect
This function shows the lightning bolt that appears before a battle/match.

### Code
```squirrel
EncountEffect();
```

## CMND_BTL_SET_POS_LOCK
This function forces characters from a team to be locked in place and not be subsituted.

### Information
* status = true/false
* character_number = character number (example: "para_cp0001")
* position_lock = the type of lock (LOCK_TYPE_KEEPER / LOCK_TYPE_FIELDER / LOCK_TYPE_BENCH)

### Code
```squirrel
CMND_BTL_SET_POS_LOCK(status, character_number, position_lock);
```

## CMND_SET_SOCCER_POSITION_ALL
This function positiones all teams characters.

```squirrel
CMND_SET_SOCCER_POSITION_ALL([
		9,
		1,
		4,
		2,
		3,
		7,
		8,
		6,
		10,
		11,
		5,
		12,
		13,
		14,
		15,
		16
	]);
```

## CMND_BTL_IS_MATCH_MEMBER
This function checks whether a character is part of the battle/match.

### Information
* team = 0 (player team) / 1 (opponent team)
* character_number = character number (example: "para_cp0008")

### Code
```squirrel
CMND_BTL_IS_MATCH_MEMBER(team, character_number);
```

## Duel Animation
This function displays the duel animation in a battle/match.

### Information
* character_type = the type character role ("ATK"/"DEF")
* number = ??? (0 / 1)
* character_number = character number (example: "para_cp0008")
* duel_type = duel animation script, refer to table (example: "vca0004")
* map = the map used for the duel (example: "mv10b01")
* spirit_number = The Fighting Spirit number (example: 13 (Poseidon))
* outcome_type = boolean to decide whether you pass or are blocked (false: blocked / true: pass)

#### Duel Animations
| Num | Name | Type | False | True |
|-----|------|------|------|-------|
| 1   | Tackle steal / ??? | vca0001 | <img src="https://github.com/user-attachments/assets/893138d0-0727-4deb-b1d9-b6779fa6fa24" width="auto" height="200"/> | <img src="https://github.com/user-attachments/assets/807ab00a-ee3b-4f79-aac1-ef408d79fc97" width="auto" height="200"/> |
| 2   | Sliding steal / ??? | vca0002 | <img src="https://github.com/user-attachments/assets/c40b417a-5cc2-4726-89ca-50210d22c418" width="auto" height="200"/> | <img src="https://github.com/user-attachments/assets/3c63138f-940c-4d25-b954-038ffc6b3ec5" width="auto" height="200"/> |
| 3   | Charge through / Charge block | vca0003 | <img src="https://github.com/user-attachments/assets/63b7c3de-2de2-4ab8-abc3-1d12cce6ca39" width="auto" height="200"/> | <img src="https://github.com/user-attachments/assets/ff58a389-e64f-4099-a74d-d07c7a557dc2" width="auto" height="200"/> |
| 4   | Pass by / Sliding steal | vca0004 | <img src="https://github.com/user-attachments/assets/9e86e4b1-05ae-4376-a88f-d540196b2d7d" width="auto" height="200"/> | <img src="https://github.com/user-attachments/assets/3dbc8bf1-c315-448d-86ba-806dc4dbf495" width="auto" height="200"/> |
| 5   | Fighting Spirit charge | vca0005 | <img src="https://github.com/user-attachments/assets/ce908ed6-fea3-4f32-a940-2f4dd1a36297" width="auto" height="200"/> | <img src="https://github.com/user-attachments/assets/a55c6258-5045-4993-9915-9248ed30494d" width="auto" height="200"/> |
| 6   | Fighting Spirit charge 2 | vca0006 | <img src="https://github.com/user-attachments/assets/536fc1c3-4fbf-4645-b92e-df55c168a091" width="auto" height="200"/> | <img src="https://github.com/user-attachments/assets/f4f69856-4a10-47ac-8259-447bbb48808c" width="auto" height="200"/> |
| 7   | Fighting Spirit charge 3 | vca0007 | <img src="https://github.com/user-attachments/assets/1f9106d8-8eeb-4b9b-a545-350dca80162f" width="auto" height="200"/> | <img src="https://github.com/user-attachments/assets/137a7a8f-7dc8-4aff-9561-7c4750074f84" width="auto" height="200"/> |
| 8   | Fighting Spirit charge 4 | vca0008 | <img src="https://github.com/user-attachments/assets/0710bf6b-4781-468d-ba3d-89713263cf4c" width="auto" height="200"/> | <img src="https://github.com/user-attachments/assets/86fef314-231a-4018-a265-49a124cee6bc" width="auto" height="200"/> |
| 9   | Fighting Spirit charge 5 | vca0009 | <img src="https://github.com/user-attachments/assets/d93454d2-3798-485e-a7ea-97d6cd514724" width="auto" height="200"/> | <img src="https://github.com/user-attachments/assets/2e26fd9d-4931-464b-8a68-3c2b89582d43" width="auto" height="200"/> |
| 10  | Fighting Spirit charge 6 | vca0010 | <img src="https://github.com/user-attachments/assets/35550631-f216-4e1b-8ac2-14d474d00067" width="auto" height="200"/> | <img src="" width="auto" height="200"/> |
| 11  | Fighting Spirit charge 7 | vca0011 | <img src="" width="auto" height="200"/> | <img src="" width="auto" height="200"/> |
| 12  | Fighting Spirit charge 8 | vca0012 | <img src="" width="auto" height="200"/> | <img src="" width="auto" height="200"/> |

#### Fighting Spirit Animations
* spirit_number = the Fighting Spirit number (example: vka0001 (Pegasus))

| Num | Name | Type |
|-----|------|------|
|1|Fighting Spirit summoning|vka[spirit_number]|
|2|Fighting Spirit shot|vkj0001|

### Code
```squirrel
CMND_INIT_SKILL_SCRIPT();
SetChrPrmDetailForSkillScriptAtMatch([character_type], [number], [character_number]);
SetAvatarDetailForSkillScript([character_type], [spirit_number]);
RunSkillScript([duel_type], [map], 0, 0, [outcome_type], false);
```

## CMND_TEAM_GP/TP_RECV_ALL
These functions recover your team FP and/or TP.

### Code
```squirrel
CMND_TEAM_GP_RECV_ALL();
CMND_TEAM_TP_RECV_ALL();
```

## CMND_SOCCER_BATTLE
This function starts the battle/match.

### Information
* map = The map used for the battle/match (example: "mf10b01")
* battle_script = The battle script used (example: "btl0007")

### Code
```squirrel
CMND_SOCCER_BATTLE(map, battle_script, {});
```

## CMND_BTL_DISABLE_RETURN_MENU
This function disables the return menu

### Code
```squirrel
CMND_BTL_DISABLE_RETURN_MENU(menuId)
```

## CMND_BTL_STOP_AI
This function stops the AI.

### Code
```squirrel
CMND_BTL_STOP_AI(entity)
```

## CMND_BTL_SET_PURPOSE
This function activates a match objective.

### Information

### Code
```squirrel
CMND_BTL_SET_PURPOSE(team, id, show, p4, p5)
```

## CMND_BTL_SET_PURPOSETEXT
This function activates a match objective text.

### Information

### Code
```squirrel
CMND_BTL_SET_PURPOSETEXT(show, textId, charaId)
```

## CMND_BTL_SET_KESHIN_INVINCIBLE
This function turns a Fighting Spirit invincible.

### Code
```squirrel
CMND_BTL_SET_KESHIN_INVINCIBLE(bool, charaId)
```

## CMND_BTL_ADD_MEMBER
This function add a temporary character to your team.

### Code
```squirrel
CMND_BTL_ADD_MEMBER(team, charaId)
```

## CMND_BTL_ADD_POINT
This function adjusts the team's score.

### Code
```squirrel
CMND_BTL_ADD_POINT(team, points)
```

## CMND_BTL_CHANGE_UNIFORM
This function changes the uniform of a character.

### Code
```squirrel
CMND_BTL_CHANGE_UNIFORM(team, uniformId)
```

## CMND_BTL_CHANGR_MEMBER_POS
This function positions a character on the field.

### Code
```squirrel
CMND_BTL_CHANGR_MEMBER_POS(team, charaId, [x,y,rot])
```

## CMND_BTL_END_MATCH
This function ends the match.

### Code
```squirrel
CMND_BTL_END_MATCH()
```

## CMND_BTL_GET_AVATER_NUM
This function returns the amount of Fighting Spirits on the field.

### Code
```squirrel
CMND_BTL_GET_AVATER_NUM()
```

## CMND_BTL_ACTIVE_TORNADE
This function activates or deactivates the tornado effect on the field.

### Code
```squirrel
CMND_BTL_ACTIVE_TORNADE(enable)
```