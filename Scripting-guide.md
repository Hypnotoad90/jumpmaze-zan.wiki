## `#import`s
To use JumpMaze scripts, insert this at the top of your map's scripts, after `#include "zcommon.acs"`:

```c
#import "scripts/map_skill.acs"
#import "scripts/constants.acs"
#import "scripts/jmgame.acs"
```

If using Doom Builder (or one of its derivatives), ensure you have the jm_core PK3 loaded as a map resource.

## Solo maps
Solo maps are the traditional Jumpmaze map: the timer starts then the map opens, and players set times when they reach the finish line.

### Initialisation
In your OPEN script:

```c
JmGameInitSolo("0 : 3 0");
JmGameSetMapMessage("Your name here", MAP_SKILL_EASY);
JmGameRun();
```

### Finish line
The finish line indicates the end of the map. When a player passes the finish line, their time is displayed on high score list. If the player is logged in and databases are enabled, then this may also save a personal best time and world record.

In a script triggered by the linedef that you want to mark as the finish line:

```c
JmGameFinishLine();
```

### Exit
In a script triggered by your exit switch:

```c
JmGameExit();
```

### Multiple routes
To make a multi-route map (e.g. `JPX2BDEM`), you must pass multiple par times to `JmGameInitSolo`. To do so, separate them by semicolons:

```c
JmGameInitSolo("0 : 3 0;1 : 2 0;2 : 5 0");
```

This example sets up three routes: route 1 with a par of 0:30, route 2 with a par of 1:20, route 3 with a par of 2:50.

Then you can use `JmGameGetPlayerRoute` to get the route a given player is playing. `JmGameGetPlayerRoute` is zero-indexed, so route 1 returns `0`, route 2 returns `1`, etc. A common use is to teleport players to the start of their route when they enter the game or respawn:

```c
function void TeleportToRoute(void) {
    int route = JmGameGetPlayerRoute(PlayerNumber());
    Teleport(100 + route);
}

Script "Enter" ENTER {
    Delay(1); // Wait a tic as ACS execution order may mean a route is selected *after* this script is run.
    TeleportToRoute();
}

Script "Respawn" RESPAWN {
    TeleportToRoute();
}
```

## Team maps
Unlike solo maps, which use a finish line, team maps use points. Points are added when specific goals are acheived on the map. When the number of points added reaches the total number of points on the map, the time is set. This makes team mode a good fit for team-oriented or non-linear maps.

### Initialisation
This must be called in an OPEN script.

```c
// First argument is the par time, second argument is the total number of map points.
JmGameInitTeam("0 : 3 0", 5);
JmGameSetMapMessage("Your name here", MAP_SKILL_MODERATE);
JmGameRun();
```

### Points
To add a team point, simply call:
```c
JmGameAddPoint();
```
in an ACS script. Ensure that anything that activates this script is not repeatable, otherwise people will be able to instantly set records by just spamming that point!

When a point is added, the name of the player who activated it is displayed, alongside the number of points they added. Team maps do not have finish lines per se, but the map is completed when the number of points added reaches the number passed to `JmGameInitTeam`.

### Exit
In a script triggered by your exit switch:

```c
JmGameExit();
```

## JMRun
JMRun maps are similar to solo maps, but each player has an individual timer. This timer starts when the player passes a start line, and ends when the player passes a finish or leave line. Examples of JMRun maps are `HYP04` and `NCJ05`.

### Initialisation
Same as solo maps, but call `JmGameInitJMRun` instead:
```c
JmGameInitJMRun("0 : 2 5");
JmGameSetMapMessage("Your name here", MAP_SKILL_EASY);
JmGameRun();
```

### Start line
To start the timer for a given player, use `JmGameStartLine`.

```c
JmGameStartLine(PlayerNumber());
```

### Leave Line
To stop the timer for the current player without saving their time, use `JmGameLeaveLine`.

```c
JmGameLeaveLine();
```

### Finish line
The finish line stops the player timer, and similar to solo will add them to the high score list and possibly save a player's personal best and map's world record. A player can start their timer again by passing the start line.

```c
JmGameFinishLine();
```

### Exiting
There are multiple ways to exit in JMRun maps.

#### Countdown and leaderboard
This method starts a countdown of a specified time, after which a leaderboard is displayed, then the map exits. The countdown replaces the timer in the bottom right.

To use this, execute script `909`, passing the duration of the countdown in minutes as the first argument.

An example, which also prints a warning to all players when activated:
```c
Script "Exit" (void) {
    PrintBold(n: 0, s: " activated the exit! The map will exit in 1 minute.");
    ACS_Execute(909, 0, 1);
}
```

#### Leaderboard
This method displays the leaderboard, and exits after.

To use this, simply call script `921` with no arguments.

#### Regular exit
You can also use `JmGameExit()` as usual to immediately exit without a countdown or leaderboard.

## Init flags

You can use init flags to control some behaviour of the game. Init flags are set with the function `JmGameSetInitFlags(flags)`, which must be called before `JmGameRun`. Combine multiple flags with a bitwise OR (the `|` operator).

The following flags are available:
* **`JMGF_MANUAL_TIMER`**  
  Does not start the timer automatically when the map starts. Note that the countdown, if enabled, will still start the timer upon ending.
* **`JMGF_MANUAL_COUNTDOWN`**  
  Does not start the countdown immediately if enabled. Call `JmGameStartOpeningCountdown();` to start the countdown manually.#
