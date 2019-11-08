## Clipboard usage:
Pasting clipboards is pretty easy, almost the same as filling blocks,
but it has a slight complication. in the **schematic** input there can
only be 2 storage containers accined, "Players" or "Schematic"
So for example, if you want to store something to another player's
clipboard. you would fill in with the schematic: `"players::%player's uuid%"`
and it will save it to a player's clipboard. but note: large schematics
can take very long for skript to load, as there is no way to create your
own variables folder. we reccomend not having more than 1 milion blocks.

## API
### Copy:
```
Syntax: BE_Copy(schematic, center location, location 1, location 2, id)
Usage: set {_r} to BE_Copy("Players::%player's uuid%", player's location, player's location, player's target block, "Example01")
Id contents:
  Start:
    finished; this is to indicate if its finished or not, starts false
    type; This is to see the type, in this case its "copy"
    totalBlocks; total amount of blocks
    schematic; name of the schematic
  During process:
    blocks; the amount of processed blocks
    time; the current duration of the process
  End:
    blocks; total blocks, again
    the total time elapsed
```

### Paste:
```
Syntax: BE_Paste(schematic, center location, id)
Usage: set {_r} to BE_Paste("Players::%player's uuid%", player's location, player's target block, "Example01")
Id contents:
  Start:
    finished; this is to indicate if its finished or not, starts false
    type; This is to see the type, in this case its "paste"
    totalBlocks; total amount of blocks
  During process:
    blocks; the amount of processed blocks
    time; the current duration of the process
  End:
    blocks; total blocks, again
    the total time elapsed
```

### Delete Schematic:
```
Syntax: BE_deleteSchematic(schematic)
Usage: set {_r} to BE_deleteSchematic("schematic::Tower")
Id contents:
  none
```