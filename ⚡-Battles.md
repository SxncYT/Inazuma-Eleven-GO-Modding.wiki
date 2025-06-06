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

| Num | Name | Type |
|-----|------|------|
|1|???|vca0001|
|2|???|vca0002|
|3|Charge through|vca0003|
|4|Pass by|vca0004|
|5|Fighting Spirit summoning|vka0009|
|6|Fighting Spirit shot|vkj0001|


### Code
```squirrel
CMND_INIT_SKILL_SCRIPT();
SetChrPrmDetailForSkillScriptAtMatch([character_type], [number], [character_number]);
SetChrPrmDetailForSkillScriptAtMatch("DEF", 1, "para_cp0150");
RunSkillScript([duel_type], [map], 0, 0, false, false);
```