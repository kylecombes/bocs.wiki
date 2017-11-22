So you want to create a puzzle for the BOCS? That's great! We've tried to make it as painless as possible to interface with all of its various inputs and outputs.

# Getting started

1. Make a copy of the file `starter_puzzle.py` in `raspi/puzzles` and name it after your puzzle (all lowercase, underscores instead of spaces).
2. Open the file and replace `PuzzleName` (toward the top of the file, after `class`) with the name of your puzzle (title case, i.e. each word is capitalized, with no spaces).

# Initializing the puzzle

When your puzzle first loads, you'll probably need to tell the BOCS which inputs you want displayed and which outputs you want showing what (as an initial prompt). Fortunately, it's relatively straightforward.

In your puzzle code, the `__init__` function is called when the puzzle is first started. You'll want to add all of your initialization code in there.

#### Displaying an input

Todo

#### Displaying something on the e-ink display

Check out [Using the E-Ink Display](https://github.com/kylecombes/poe-bocs/wiki/Using-the-E%E2%80%90Ink-Display) for information on how to display text or an image on the e-ink display (it's quite simple).

# Reacting to player input

Whenever the player interacts with the BOCS, an event is generated and passed to your `user_input_event_received` function. The `event` parameter is an object with the attributes `id`, `data` and `extras`. The first tells you what event happened (you might not even care about it), the second is the associated data for that event (if any) and the last is any associated extra data (if any). A listing of all possible event types and their associated data can be seen below.

| id                    | data                                                                                            | extras                                                                           |
|-----------------------|-------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| START_BUTTON_PRESS    | N/A                                                                                             |                                                                                  |
| NUMERIC_KEYPAD_PRESS  | the key pressed, encoded as a string (possible values are `"0"` through `"9"`, `"*"` and `"#"`) |                                                                                  |
| TRELLIS_PRESS         | the id of the key pressed (0-15, where 0 is the top left and 15 is the bottom right)            |                                                                                  |
| DRAWER_STATE_CHANGE   | `1` for open, `0` for closed                                                                    | If the drawer is closed, this will be the measured height of the object (in cm). |
| TELEGRAPH_PRESS       | the duration of the button press (in ms)                                                        |                                                                                  |
| PIANO_KEYBOARD_CHANGE | TBD                                                                                             |                                                                                  |

When checking the `id`, you'll need to prefix the event name with `EventTypes.`, like so:

   ```python
   # Check to see if the start button was pressed
   if event.id == EventTypes.START_BUTTON_PRESS:
      # TODO Do something
   ```