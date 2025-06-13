# ⚡ Battle
This page shows a summary about code functions related to battles/matches.

## Encounter Bolt
This function shows the lightning bolt that appears before a battle/match.

### Code
```squirrel
EncountEffect();
```

## Position Lock
This function forces characters from a team to be locked in place and not be subsituted.

### Information
* status = true/false
* character_number = character number (example: "para_cp0001")
* position_lock = the type of lock (LOCK_TYPE_KEEPER / LOCK_TYPE_FIELDER / LOCK_TYPE_BENCH)

### Code
```squirrel
CMND_BTL_SET_POS_LOCK([status], [character_number], [position_lock]);
```

## Position All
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

## Battle Check
This function checks whether a character is part of the battle/match.

### Information
* team = 0 (player team) / 1 (opponent team)
* character_number = character number (example: "para_cp0008")

### Code
```squirrel
CMND_BTL_IS_MATCH_MEMBER([team], [character_number]);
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
| Num | Name | Type | True | False |
|-----|------|------|------|-------|
|1|Tackle steal / ???|vca0001|<img src="https://github.com/user-attachments/assets/893138d0-0727-4deb-b1d9-b6779fa6fa24" width="auto" height="200"/>|<img src="https://github.com/user-attachments/assets/807ab00a-ee3b-4f79-aac1-ef408d79fc97" width="auto" height="200"/>|
|2|Sliding steal / ???|vca0002|<img src="" width="auto" height="200"/>|<img src="" width="auto" height="200"/>|
|3|Charge through / Charge block|vca0003|<img src="" width="auto" height="200"/>|<img src="" width="auto" height="200"/>|
|4|Pass by / Sliding steal|vca0004|<img src="" width="auto" height="200"/>|<img src="" width="auto" height="200"/>|
|5|Fighting Spirit charge|vca0005|<img src="" width="auto" height="200"/>|<img src="" width="auto" height="200"/>|
|6|Fighting Spirit charge 2|vca0006|<img src="" width="auto" height="200"/>|<img src="" width="auto" height="200"/>|
|7|Fighting Spirit charge 3|vca0007|<img src="" width="auto" height="200"/>|<img src="" width="auto" height="200"/>|
|8|Fighting Spirit charge 4|vca0008|<img src="" width="auto" height="200"/>|<img src="" width="auto" height="200"/>|
|9|Fighting Spirit charge 5|vca0009|<img src="" width="auto" height="200"/>|<img src="" width="auto" height="200"/>|
|10|Fighting Spirit charge 6|vca0010|<img src="" width="auto" height="200"/>|<img src="" width="auto" height="200"/>|
|11|Fighting Spirit charge 7|vca0011|<img src="" width="auto" height="200"/>|<img src="" width="auto" height="200"/>|
|12|Fighting Spirit charge 8|vca0012|<img src="" width="auto" height="200"/>|<img src="" width="auto" height="200"/>|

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

## Team Recovering
These functions recover your team FP and/or TP.

### Code
```squirrel
CMND_TEAM_GP_RECV_ALL();
CMND_TEAM_TP_RECV_ALL();
```

## Start battle/match
This function starts the battle/match.

### Information
* map = The map used for the battle/match (example: "mf10b01")
* battle_script = The battle script used (example: "btl0007")

### Code
```squirrel
CMND_SOCCER_BATTLE([map], [battle_script], {});
```