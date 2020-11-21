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
TAS controls use the `.txt` file extension and are split into files, one file for each level, which are also sorted into folders for each level type (see "Level Naming System" above) under `/tas`.

Each level has a corresponding set of inputs located at `/tas/<level type>/XX.txt` (where XX is a 2 digit number).

> Note: please use zero-padded file names such as _02.txt_ instead of _2.txt_

The inputs are written in the following format:

```
fireboy:
u 5, r 10   # this is a comment
l 8         # everything after the '#' character is ignored
s 5         # which may be helpful for annotation purposes
r 10

watergirl:
r 10
l 2
```

For example, the above code will do the following:
```
fireboy:
Hold RIGHT for 10 frames, and hold UP at the same time as this for the first 5 frames.
After the 10 frames, hold LEFT for 8 frames
After the 8 frames, sleep for 5 frames
After the 5 frames, hold RIGHT for 10 frames

watergirl:
Hold RIGHT for 10 frames
After the 10 frames, hold LEFT for next 2 frames
```
The commands on any single line (separated by commas) will be executed simulatenously, however, you can make some of those commands last less than others -- such as holding down RIGHT for 10 frames and also hold down UP at the same time too, but only for the first 5 frames (the first line of the example above)

Commands on every new line will be executed sequentially, directly after the longest running command of the previous line.

The files must be split into a section for each character, marked with `fireboy:` and `watergirl:`.
The first command of each section corresponds to what the TAS should do on the first frame (as soon as the level starts) for each character.

## Commands
Commands are of the format:
```
X 200
```
Where the second part is the duration and `X` is:
| `x` | Description |
|---|-------------|
| u | _Up_ button          |
| r | _Right_ button       |
| l | _Left_ button        |
| s | Sleep       |