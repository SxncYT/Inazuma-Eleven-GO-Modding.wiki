# ⚡ Sound
This page shows a summary about code functions related to sound.

## CMND_SND_OPEN_BGM
This function reads a soundtrack.

### Code
```squirrel
local hEvSnd = CMND_SND_OPEN_BGM("M_13");
```

## CMND_SND_PLAY
This function plays a stored sound track.

### Code
```squirrel
CMND_SND_PLAY(hEvSnd);
```

## CMND_SND_IS_LOADING
This function checks whether the sound track is still loading.

### Code
```squirrel
CMND_SND_IS_LOADING(hEvSnd)
```

## CMND_SND_GET_BGM_SNDID
This function reads the map background sound.

### Code
```squirrel
local hMapSnd = CMND_SND_GET_BGM_SNDID();
```

## CMND_SND_CLOSE
This function closes the map's background sound.

### Code
```squirrel
CMND_SND_CLOSE(hMapSnd, 60);
```

## CMND_SND_IS_PLAYING
This function checks whether the sound is playing.

### Code
```squirrel
CMND_SND_IS_PLAYING(hMapSnd)
```

## ScEventContinuousBGMAtMatch
This function continues the selected sound track in a match.

### Code
```squirrel
ScEventContinuousBGMAtMatch("M_05");
```