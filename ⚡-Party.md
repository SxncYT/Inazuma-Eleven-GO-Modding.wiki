# ⚡ Party
This page shows a summary about code functions related to the party.

## AddParty
This function adds a character to your party.

### Information
* character_id = the character id (example: "para_cp0008")
* party_lock = key member of the team (boolean)
* spirit_enable = Fighting Spirit enabled (boolean)
* spirit_lock = Fighting Spirit locked (boolean)
* level = the level of the character

### Code
```squirrel
AddParty(character_id, party_lock, spirit_enable, spirit_lock, level)
```

## CMND_ADD_PARTY
This function adds a npc to your party.

### Code
```squirrel
CMND_ADD_PARTY(charaId)
```