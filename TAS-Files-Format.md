All TAS programming related files belong under the `/tas` directory.
This includes the order that the TAS should visit each level, and the sequence of controls for each level.

# Level Naming System
Internally, the game splits up the levels into three "types", `adventure`, `puzzle` and `speed`.

The levels are referred to in the game code with the format `1_1`, `1_2`, ..., `2_1`, `2_2`, ... and so on, where the first number represents the level type and the second number is a level number, where:
```
1 = adventure
2 = puzzle
3 = speed
```

# levels.txt

`/tas/levels.txt` contains the list of levels to be visited, and the order in which they should be visited in the following format:
```
1,1
1,2
2,1
```
Where the first number is the _level type_ (see above) and the second number is the level number.

# Controls
TAS controls use the `.txt` file extension and are split into files, one file for each level, which are also sorted into folders for each level type (see "Level Naming System" above) under `/tas`