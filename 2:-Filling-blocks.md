## Id usage:
Before we are gonna start diving in, we have to first understand id's.
Id's are a way getting data from the process, for example max blocks,
Total time, etc. each function can have different results.
An id usually needs to contain a unique string, stored in the process,
For example: "PasteTower-2158915716"
If you have another with the same id, they will interfear

## API
### Fill:
```
Syntax: BE_Fill(blocks, location 1, location 2, id)
Usage: set {_r} to BE_Fill([stone,wool], player's location, player's target block, "Example01")
Id contents:
  Start:
    finished; this is to indicate if its finished or not, starts false
    type; This is to see the type, in this case its "fill"
    totalBlocks; total amount of blocks
  During process:
    blocks; the amount of processed blocks
    time; the current duration of the process
  End:
    blocks; total blocks, again
    the total time elapsed
```

### Replace:
```
Syntax: BE_Replace(input, replace, location 1, location 2, id)
Usage: set {_r} to BE_Fill([stone, red_wool], diamond_block, player's location, player's target block, "Example01")
Id contents:
  Start:
    finished; this is to indicate if its finished or not, starts false
    type; This is to see the type, in this case its "replace"
    totalBlocks; total amount of blocks
  During process:
    blocks; the amount of processed blocks
    time; the current duration of the process
  End:
    blocks; total changed blocks
    the total time elapsed
```