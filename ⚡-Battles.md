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

## CMND_INIT_SKILL_SCRIPT
This function starts the skill scene.

### Code
```squirrel
CMND_INIT_SKILL_SCRIPT();
```

## SetChrPrmDetailForSkillScriptAtMatch
This function sets up the character for the skill scene.

### Information
* character_type = the type character role ("ATK"/"DEF")
* team_side = the character of a team (0: player team / 1: opponent team)
* character_number = character number (example: "para_cp0008")

### Code
```squirrel
SetChrPrmDetailForSkillScriptAtMatch(character_type, team_side, character_number);
```

## SetAvatarDetailForSkillScript
This function loads a Fighting Spirit for the skill scene.

### Information
* character_type = the type character role ("ATK"/"DEF")
* spirit_number = the Fighting Spirit number (example: vka0001 (Pegasus))

### Code
```squirrel
SetAvatarDetailForSkillScript(character_type, spirit_number);
```

## RunSkillScript
This function runs the skill scene with the loaded objects.

### Information
* duel_type = duel animation script, refer to table (example: "vca0004")
* map = the map used for the duel (example: "mv10b01")
* outcome_type = boolean to decide whether you pass or are blocked (false: blocked / true: pass)
* spirit_number = The Fighting Spirit number (example: 13 (Poseidon))

|Num|Type|False|True|
|---|----|-----|----|
|1|vca0001|<img src="https://github.com/user-attachments/assets/9a3bd800-540a-41d0-b3c2-6113176dd483" width="200" height="auto" />|<img src="https://github.com/user-attachments/assets/99897bec-bf6d-4b1d-9348-8103184848b7" width="200" height="auto" />|
|2|vca0002|<img src="https://github.com/user-attachments/assets/739dd999-93ce-4967-8311-c245c349bf52" width="200" height="auto" />|<img src="https://github.com/user-attachments/assets/1c7534ca-bffd-46d5-95f1-1c1f4ecaf27f" width="200" height="auto" />|
|3|vca0003|<img src="https://github.com/user-attachments/assets/4e0dac66-6a5b-46e9-87b3-c1957af4e35a" width="200" height="auto" />|<img src="https://github.com/user-attachments/assets/e4c25d23-a405-4901-b890-5d7a6b57ceef" width="200" height="auto" />|
|4|vca0004|<img src="https://github.com/user-attachments/assets/807c7f6a-2209-400c-9a19-e3d057e0c6d8" width="200" height="auto" />|<img src="https://github.com/user-attachments/assets/d83849b8-74f5-408e-820a-2dcc34a351ce" width="200" height="auto" />|
|5|vca0005|<img src="https://github.com/user-attachments/assets/e944fa24-2bba-4f1b-ad51-279a6d34ff99" width="200" height="auto" />|<img src="https://github.com/user-attachments/assets/3f83a842-0879-434c-9739-86ad57675262" width="200" height="auto" />|
|6|vca0006|<img src="https://github.com/user-attachments/assets/b6a1b084-a782-4f93-b3b9-e0a733e3f531" width="200" height="auto" />|<img src="https://github.com/user-attachments/assets/a53e820a-1e53-4940-8f76-380c763e635b" width="200" height="auto" />|
|7|vca0007|<img src="https://github.com/user-attachments/assets/7f702e4d-3f31-4d8b-8dc6-86a586517597" width="200" height="auto" />|<img src="https://github.com/user-attachments/assets/2e77f1e9-002f-4e45-96b0-c8927bac3e3b" width="200" height="auto" />|
|8|vca0008|<img src="https://github.com/user-attachments/assets/dbf77ac2-b7bc-441c-b227-dcbcdcc6a277" width="200" height="auto" />|<img src="https://github.com/user-attachments/assets/7e3fdcfe-43ad-4002-be59-efd8b016194b" width="200" height="auto" />|
|9|vca0009|<img src="https://github.com/user-attachments/assets/c024561e-25ae-4b8c-9e9c-51be8fa2c9ee" width="200" height="auto" />|<img src="https://github.com/user-attachments/assets/658d85da-56e8-44e7-8539-e29448f71614" width="200" height="auto" />|
|10|vca0010|<img src="https://github.com/user-attachments/assets/612e5e82-1063-4084-b9b4-a5a8a97aa0ad" width="200" height="auto" />|<img src="https://github.com/user-attachments/assets/cb921e1e-1f6a-4dad-b734-e49f5f53d142" width="200" height="auto" />|
|11|vca0011|<img src="https://github.com/user-attachments/assets/88c4d4f3-b068-4b25-b01d-1c4a483a82e2" width="200" height="auto" />|<img src="https://github.com/user-attachments/assets/32be1531-0bf5-42a6-adad-ff7dc6cae8fa" width="200" height="auto" />|
|12|vca0012|<img src="https://github.com/user-attachments/assets/7732f171-6ca9-4f83-bd53-b87a659bc629" width="200" height="auto" />|<img src="https://github.com/user-attachments/assets/eac93c77-827c-4889-8a1d-c6111017c482" width="200" height="auto" />|
|13|vca0013|<img src="https://github.com/user-attachments/assets/40caceec-7e3a-4607-a604-0698434bd694" width="200" height="auto" />|<img src="https://github.com/user-attachments/assets/fd13b6fe-2846-4928-80d0-e5edfb8af9ad" width="200" height="auto" />|

| Num | Name | Type |
|-----|------|------|
|1|Fighting Spirit summoning|vka[spirit_number]|
|2|Fighting Spirit shot|vkj0001|

### Code
```squirrel
RunSkillScript(duel_type, map, 0, 0, outcome_type, false);
```

## CMND_TEAM_GP_RECV_ALL
This function recovers your team GP/FP.

### Code
```squirrel
CMND_TEAM_GP_RECV_ALL();
```

## CMND_TEAM_TP_RECV_ALL
This function recovers your team TP.

### Code
```squirrel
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

### Information
* team_side = the team (0: player team / 1: opponent team)
* character_id = the character id (example: "para_cp0005")
* team_position = the int position on the field

### Code
```squirrel
CMND_BTL_CHANGR_MEMBER_POS(team_side, character_id, team_position)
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

## CMND_GET_PARAM_ID_RANDOM
This function gets a random character id.

### Information
* team_side = the team's character (0: player team / 1: opponent team)
* param = boolean
* character_id = all these parameters include characters (example: "para_cp0302")
_Note: you can use as many character_id as you need to fill in the array._

### Code
```squirrel
local tacs_id_5 = CMND_GET_PARAM_ID_RANDOM(team_side, param, character_id);
```

## CreateEvLowMdlForMatchNoBustup
This function creates a character for the match.

### Information
* name_string = the name for the object (example: "tacs1L")
* character_id = the character id or generated random character
* team_side = the team's character (0: player team / 1: opponent team)

### Code
```squirrel
local tacs1 = CreateEvLowMdlForMatchNoBustup(name_string, isEvUpperDisp, character_id, team_side);
```

## RunTactics
This function runs the tactics scene.

### Information
* tactic_script = the tactic used (example: "wht0010")
* attacking_team = the attacking characters array (variable)
* defending_team = the defending characters array (variable)

### Code
```squirrel
RunTactics(tactic_script, attacking_team, defending_team);
```

## CMND_BTL_SET_SHOES_AND_GLOVE
This function sets the shoes and gloves of a team.

### Information
* team_side = the team (0: player team / 1: opponent team)
* shoes_id = the shoes id (example: "ssa0001")
* gloves_id = the gloves id (example: "sga0001")

### Code
```squirrel
CMND_BTL_SET_SHOES_AND_GLOVE(team_side, shoes_id, gloves_id);
```

## CMND_BTL_CHANGE_UNIFORM
This function changes the uniform in a match for a character.

### Information
* team_side = the team (0: player team / 1: opponent team)
* character_id = the character id (example: "para_cp0005")
* uniform_id = the int uniform id
* uniform_number = the int uniform number

### Code
```squirrel
CMND_BTL_CHANGE_UNIFORM(team_side, character_id, uniform_id, uniform_number);
```

## CMND_BTL_SET_FORCE_WIN
This function forces a character to win all duels.

### Information
* win_chance = boolean to enable/disable the force win
* character_id = the character id (example: "para_cp0308")

### Code
```squirrel
CMND_BTL_SET_FORCE_WIN(win_chance, character_id);
```

## CMND_BTL_SET_FORCE_TOUGH_ONLY_TP
This function enables infinite TP for a character.

### Information
* tp_trigger = boolean to enable/disable the infinite TP
* character_position = the int position of a character
* team_side = the team (0: player team / 1: opponent team)

### Code
```squirrel
CMND_BTL_SET_FORCE_TOUGH_ONLY_TP(tp_trigger, character_position, team_side, true);
```

## CMND_BTL_GET_RESULT
This function returns a boolean of the match results

### Code
```squirrel
CMND_BTL_GET_RESULT();
```

## CMND_BTL_SET_EVPARAM
This function runs a script scene.

### Code
```squirrel
CMND_BTL_SET_EVPARAM(42015000);
```

## CMND_BTL_SET_AVATER
This function sets a Fighting Spirit to a character.

### Information
* character_id = the character id (example: "para_cp0005")
* avatar_id = the avatar id (example: "ck0025")
* team_side = the team (0: player team / 1: opponent team)

### Code
```squirrel
CMND_BTL_SET_AVATER(character_id, avatar_id, team_side);
```

## CMND_BTL_SET_BALL_HAVE
This function gives the ball to a character.

### Information
* team_side = the team (0: player team / 1: opponent team)
* character_id = the character id (example: "para_cp0005")

### Code
```squirrel
CMND_BTL_SET_BALL_HAVE(team_side, character_id);
```

## CMND_BTL_GET_POINT
This function returns the points scored of a team.

### Information
* team_side = the team (0: player team / 1: opponent team)

### Code
```squirrel
CMND_BTL_GET_POINT(team_side)
```

## CMND_BTL_GET_MATCH_TIME
This function returns the current match time.

### Code
```squirrel
CMND_BTL_GET_MATCH_TIME();
```

## CMND_BTL_ADD_POINT
This function adds points to either teams.

### Information
* player_points = the player team's points added
* opponent_points = the opponent team's points added

### Code
```squirrel
CMND_BTL_ADD_POINT([
		player_points,
		opponent_points
	]);
```

## CMND_BTL_SET_MATCH_RESTART
This function restarts the match scene to having to click start again.

### Code
```squirrel
CMND_BTL_SET_MATCH_RESTART(0);
```

## CMND_BTL_SET_POINT_HISTORY
This functions stores the scored point to the goal log screen.

### Information
* team_side = the team (0: player team / 1: opponent team)
* param = ??? (int)
* point_time = the time scored (Store the current match time and  divide it by 60: time / 60)
* character_id = the character who scored (example: "para_cp0308")

### Code
```squirrel
CMND_BTL_SET_POINT_HISTORY(team_side, param, point_time, character_id);
```