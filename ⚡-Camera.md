# ⚡ Camera
This page shows a summary about code functions related to the camera.

## ✦ CMND_GET_ACT_CAMERA
This function get the scene camera.

### Code
```squirrel
local hCam = CMND_GET_ACT_CAMERA();
```

## ✦ CamCtrlInit
This function initializes the camera.

### Code
```squirrel
CamCtrlInit(hCam);
```

## ✦ CamCtrlSetPosRef
This function positions the camera for the scene.

### Information
* camera_variable = the variable of the initialized camera
* x_position = the x position of the camera
* z_position = the z position of the camera
* y_position = the y position of the camera
* x_ref = the x ref of the camera
* z_ref = the z ref of the camera
* y_ref = the y ref of the camera

### Code
```squirrel
CamCtrlSetPosRef([camera_variable], [
		[x_position],
		[z_position],
		[y_position],
		[x_ref],
		[z_ref],
		[y_ref]
	]);
```

## ✦ SetExitRpgCamera
This functions restore the camera to the default gameplay one.

### Code
```squirrel
SetExitRpgCamera()
```

## ✦ CamCtrlExit
This functions disables manual control of the camera.

### Code
```squirrel
CamCtrlExit()
```

## ✦ CMND_DELETE_CAMERA
This functions deletes the camera handle.

### Code
```squirrel
CMND_DELETE_CAMERA(hCam)
```

## ✦ CMND_BRIGHT_FADE
This functions fades screen brightness.

### Code
```squirrel
CMND_BRIGHT_FADE(1)
CMND_BRIGHT_FADE_ALL(1)
```