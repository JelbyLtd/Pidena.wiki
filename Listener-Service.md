## The Device Listener Service

If a device is configured with real-world inputs (other than environment sensors), the device will create a listener for each switch, rotary encoder, etc. Inputs must be associated with an variable for it to action. i.e. A switch must be associated with a binary value and analogue inputs must be associated with an integer of a specified precision.

As well as the variable which each input must action, there needs to be intermediary step which defines what action to take. i.e. Does a binary switch toggle states or implicitly set to a given value? Does a faster turn of the rotary encoder increment/decrement in larger steps? Does an integer loop back to zero after reaching ceiling value? Such declarations are called 'Action Rules' and each action must have at least one.
