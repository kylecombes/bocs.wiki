# Initialization

To use the telegraph button, you'll need to first need to import the `TelegraphButtonState` class by adding the following line to the top of your Python file:

   ```python
   from raspi.io_states.telegraph_button_state import TelegraphButtonState
   ```

Then you'll need to create a `TelegraphButtonState` object in your puzzle's `__init__` method, like so:

   ```python
   def __init__(self, old_state_json=None):
      # Your old code here

      self.telegraph_button_state = TelegraphButtonState()
   ```

# Updating the state

The `TelegraphButtonState` has one method you can call:

  * `set_visible(is_visible)` - pass in `True` to show the Trellis, or `False` to hide it

After you've updated the state object, you need to tell the BOCS to send the new state to the Arduino that is responsible for the telegraph button. (In our case, that Arduino is simply known as `ARDUINO1`, because it does many things.)

To turn show the telegraph button, you would use the following code:

   ```python
   self.telegraph_button_state.set_visible(True)
   self.update_io_state(ARDUINO1, self.telegraph_button_state)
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