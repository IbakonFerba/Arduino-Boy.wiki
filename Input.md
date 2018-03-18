The button inputs of the Arduino-Boy are managed in the `Input` class and can be used by utilizing the *Observer Pattern* (You can find details on how to use it in this project [here](../wiki/Observer-Pattern "Observer Pattern")). Every class that needs to use button inputs just needs to register itself as Observer in the global instance of `Input` that is defined in [the main file of the sketch](../blob/master/ArduinoBoy/ArduinoBoy.ino "ArduinoBoy.ino").
When you are using my Operating System and write a program inherited from [`ArduinoBoyProgram`](../blob/master/ArduinoBoy/ArduinoBoyProgram.h), a pointer to that instance of `Input` is passed into the `startProgram` and the `stopProgram` function to add and remove the program as an input observer at the start and stop of the program.

The pins that are used for the buttons are defined in the [header](../blob/master/ArduinoBoy/Input.h "Input.h") of this class. The pins are configured as `INPUT_PULLUP`, so if the button is **not pressed** they read `1` and if the button **is pressed** they read `0`.

Every frame a button is pressed, the class notifies all of its observers with a `Message` (more on that [here](../wiki/Observer-Pattern "Observer Pattern")) having either `MessageType::INPUT_LEFT, MessageType::INPUT_RIGHT, MessageType::INPUT_UP` or `MessageType::INPUT_DOWN` as the `type`.

Additionally, it can have `SecondaryMessageType:: JUST_PRESSED` as `secondaryType` if the button was pressed in this frame and not pressed in the frame before. Otherwise the `secondaryType` is `SecondaryMessageType::STD`.

The input events are the first thing that happens in a frame.