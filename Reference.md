# Format

New lines are significant, each item must be on a separate line but initial whitespace is ignored.

Comment lines start with hash or are enclosed by /* */. 

# Directives

* scene <name> - starts a new scene (and ends previous one)
* end scene - ends current scene
* finish - stop processing commands (everything else ignored)
* end file - same as above
* include <file> - read file as if inserted at this point
* display height/width <value> - sets window dimensions
* display fullscreen - full screen window
* display rotate left/right - for displays placed on end

# Triggers

* begin - runs on scene load (or file load if at top level)
* after <duration> - runs after duration has elapsed from scene start
* on key <key> -runs when key is pressed
* on click - runs when any mouse key is pressed
* at time <timecode> - runs when time of day matches the timecode
* each time <timecode> - runs when time of day matches timecode (including wild cards)
* every <duration> - runs after duration has elapsed from scene start and repeats
* when (expression) - Evaluated once per second, runs if the Python expression is truthy

# Commands

# Variables

All variables start with $. Unset variables cause an error. 

Variables are local to scenes, to access variables in other scenes use $<scene-name>:variable.

Create / update variables with the make command, e.g.

```
make COUNT be 1
make COUNT be ($COUNT + 1)
```

## Built-in Variables

* $SECOND - current second (0 - 59)
* $MINUTE - current minute (0 - 59)
* $HOUR - current hour (0 - 23)
* $WIDTH - width of the display in pixels
* $HEIGHT - height of the display in pixels
* $FRAMERATE - update rate of display (for Pygame, not the physical device)
* $CENTREX, CENTREY - x, y coordinates of the centre of the display
* $MOUSEX, $MOUSEY - current x & y coordinates of mouse
* $PERCENT - random value from 0 to 100, set on use
* $CHANCE - random value from 0.0 to 1.0, set on use
* $RANDOMX, $RANDOMY - random values somewhere within the current window 
* $KEY - key currently being pressed (None if none pressed)
* $LASTKEY - last key that was pressed
* $CLICKX, $CLICKY - x & y coordinates of the last time the mouse was clicked

