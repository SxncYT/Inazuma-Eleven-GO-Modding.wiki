# ⚡ Dialogue
This page shows a summary about code functions related to dialogue.

## CreateSpeech
This function runs a dialogue line.

### Information
* speech_id = the dialogue file used (example: "ev100")

### Code
```squirrel
CreateSpeech(speech_id);
```

## CMND_RESET_TALK_CHARA
This functions clears the dialogue state and speaker queue.

### Code
```squirrel
CMND_RESET_TALK_CHARA()
```

## CMND_MESWIN_LOCK
This function enters the dialogue mode (disables other inputs).

### Code
```squirrel
CMND_MESWIN_LOCK()
```

## CMND_MESWIN_UNLOCK
This function exits the dialogue mode (enables other inputs).

### Code
```squirrel
CMND_MESWIN_UNLOCK()
```

## CMND_MESWIN_GET_SEL
This function shows the yes/no selection option.

### Information
Store the function inside a variable and use an if/else statement to check
whether the variable is 1 (No) or 0 (Yes).

### Code
```squirrel
CMND_MESWIN_GET_SEL()
```

## CreateMonologue
This function display a monologue scene.

### Information
* dialogue_script = the dialogue script string (example: "ev200")
* dialogue_screen = the screen the dialogue is displayed on (SCREEN_A: top screen / SCREEN_B: bottom screen)

### Code
```squirrel
CreateMonologue(dialogue_script, dialogue_screen);
```