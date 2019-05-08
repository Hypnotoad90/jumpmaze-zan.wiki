Solo maps are your typical Jumpmaze maps: linear, and players are timed from the start of the map until they reach a finish line.

## ACS code
### `#import`s
```c
#import "scripts/map_skill.acs"
#import "scripts/constants.acs"
#import "scripts/jmgame.acs"
```

### Initialisation
In your OPEN script:

*These functions should only be called once per map!*

```c
JmGameInitJMRun("0 : 3 0"); // argument is the par time of your map
JmGameSetMapMessage("Your name here", MAP_SKILL_EASY);
JmGameRun();
```

### Finish line
In a script triggered by the linedef that you want to mark the finish:

```c
JmGameFinishLine();
```

### Exit switch
In a script triggered by your exit switch:

```c
JmGameExit();
```