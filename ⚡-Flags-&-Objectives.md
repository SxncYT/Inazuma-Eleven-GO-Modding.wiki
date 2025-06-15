# ⚡ Flags & Objectives
This page shows a summary about code functions related to flags & objectives.

## CMND_GET_GLOBAL_BIT_FLAG
This functions read the state of a flag.

### Code
```squirrel
CMND_GET_GLOBAL_BIT_FLAG(flagId)
```

## CMND_SET_GLOBAL_BIT_FLAG
This functions changes the state of a flag.

### Code
```squirrel
CMND_SET_GLOBAL_BIT_FLAG(flagId, bool)
```

## SetGameSubPhase
This function shows the new task.

### Information
* phase_number = the number for a specific phase (example: 10010010)
* phase_status = the status of the phase (true: activated / false: finished)

### Code
```squirrel
SetGameSubPhase(phase_number, phase_status);
```
