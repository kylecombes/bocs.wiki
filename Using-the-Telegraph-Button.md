# Initialization

To use the telegraph button, you'll need to first need to import the `RotaryState` class by adding the following line to the top of your Python file:

   ```python
   from raspi.io_states.rotary_state import RotaryState
   ```

Then you'll need to create a `RotaryState` object in your puzzle's `__init__` method, like so:

   ```python
   def __init__(self, old_state_json=None):
      # Your old code here

      self.rotary_state = RotaryState()
   ```

# Updating the state

The `RotaryState` has one method you can call:

  * `set_mode(mode)` - sets which input (if any) is visible. Valid values are `RotaryState.CLOSED`, `RotaryState.TRELLIS` and `RotaryState.TELEGRAPH`.

After you've updated the state object, you need to tell the BOCS to send the new state to the Arduino that is responsible for the rotary. (In our case, that Arduino is simply known as `ARDUINO1`, because it does many things.)

To turn the rotary to display the telegraph button, you would use the following code:

   ```python
   self.rotary_state.set_mode(RotaryState.TELEGRAPH)
   self.update_io_state(ARDUINO1, self.rotary_state)
   ```

# Responding to button presses

Whenever the player presses the telegraph button, your event callback function (`user_input_event_received`, if you didn't rename it) is called. To check if the event was a telegraph button press, simply check `event.id`. You can then get the amount of time the button was held down for by looking at `event.data`.

   ```python
   def user_input_event_received(self, event):
      # Some other code here, perhaps

      if event.id == EventType.TELEGRAPH_BUTTON_PRESS:
         duration = event.data  # The amount of time the button was held down for (in ms)
         # Do something here
   ```