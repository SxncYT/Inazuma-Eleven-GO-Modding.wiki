# ⚡ Telop
This page shows a summary about code functions related to images shown on the screen.

## CMND_LOAD_IMAGE
This function loads a background image.

### Information
* image_name = the name for the image (example: "\x008cx\x008d\x0090\x0094w\x008ci")
* image_path = the path of the image (example: "data/img/cut0106.xi")

### Code
```squirrel
local hImg3 = CMND_LOAD_IMAGE(image_name, image_path);
```

## CMND_DELETE_IMAGE
This function deletes an image.

### Code
```squirrel
CMND_DELETE_IMAGE(hImg3);
```

## ChapterTitleCall
This function shows the chapter title screen.

### Code
```squirrel
ChapterTitleCall("01");
```

## ShowTutorial2
This functions display a tutorial screen.

### Information
tutorial_id = the id of the tutorial screen (example: "tt1041")
screen = the screen placement of the tutorial (1: bottom / 2: top)

### Code
```squirrel
ShowTutorial2(tutorial_id, screen);
```

## ShowStoryChart
This function shows the story progress chart.

### Code
```squirrel
ShowStoryChart();
```

## GameOver
This function displays the game over screen and returns the player to the title screen.

### Code
```squirrel
GameOver();
```

## PlayMovie
This function plays a cutscene video.

### Information
* scene_script = the script file of the scene playing (example: "scene06")
* scene_audio = the audio used for the scene playing (example: "a4m04a")

### Code
```squirrel
PlayMovie(scene_script, scene_audio, false, false, false, EV_MOVIE_FADE_IN);
```

## CMND_MAKE_CHILD_MENU_SCENE
This function displays a menu screen.

### Types of menu's
| name | string |
|------|--------|
| Formation | "FormationMenu" |
| Organize | "OrganizeMenu" |

### Code
```squirrel
CMND_MAKE_CHILD_MENU_SCENE("OrganizeMenu");
```

## CMND_IS_RUN_CHILD_SCENE
This function checks whether a menu scene is running.

### Code
```squirrel
CMND_IS_RUN_CHILD_SCENE()
```