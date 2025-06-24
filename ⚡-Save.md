# ⚡ Save
This page shows a summary about code functions related to savefiles.

## SaveRun
This function gives the option to save the game.

### Information
* phase_num = the chapter (example: 2)
* saved_map = the map assigned to the save (example: "mr10b01")
* saved_position = the player position on the map (example: 0,0,20)

### Code
```squirrel
SaveRun(phase_num, saved_map, [saved_position]);
```