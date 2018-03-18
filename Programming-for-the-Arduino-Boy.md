Programming a program for the Arduino Boy using my Operating System is pretty straight foreward. I provided a base class for all Programs, `ArduinoBoyProgram` as an interface for the operating system to communicate with any program. As long as you implement all functions of that class, your program should run. There are however still some things to consider, and I will talk about those things here.

When you create a new program, the first thing you should do is register it in the Operating System, otherwise it won't appear on the Arduino-Boy. To do this you have to open [OperatingSystem.h](../blob/master/ArduinoBoy/OperatingSystem.h) and update `NUM_OF_PROGRAMS` in line 68 and add an instance of the new program to the array `m_programs` in line 69.

Every `ArduinoBoyProgram` has an Icon that is displayed in the menu and a title that is shown when the program is started.
They are stored in the `ArduinoBoyProgramm` base class in lines 15 and 16:
```C
String title = "";
byte icon[HEIGHT] = {0, 0, 0, 0, 0, 0, 0, 0};
``` 

The icon is stored in the compressed format that is explained [here](../wiki/Sprites-and-Bitmaps "Sprites and Bitmaps"). I recommend having a function to set those values in every program that is called in the constructor of the program:
```C
void setMenuInfo() {
  title = "YourTitle";

  byte ic[HEIGHT] = {60,66,161,145,137,133,66,60};
  for (byte row = 0; row < HEIGHT; ++row) {
    icon[row] = ic[row];
  }
}
```
You can use the [Icon Creator](../wiki/Utility-Programs#icon-creator) to conveniently create those icons.


## ArduinoBoyProgram Functions
`ArduinoBoyProgram` has four purely virtual functions that you have to implement and that you can use for the execution of your program.

### startProgram
Usage in your program:
```C
void startProgram(Input* ptrInputManager) override;
```
`startProgram` is called every time you select the program in the menu after the title finished scrolling through the display. It gets passed the [Input Manager](../wiki/Input) so you can register the program to listen for input events (Your program has to be also derived from `Observer` for thsi, more on that [here](../wiki/Observer-Pattern "Observer Pattern"))

You can do all the setup your program needs in this function.

### stopProgram
Usage in your program:
```C
void stopProgram(Input* ptrInputManager) override;
```
`stopProgramm is called every time you terminate the program by going back to the menu of the Arduino-Boy. It gets passed the [Input Manager](../wiki/Input) so you can unregister the program from receiving input events, so it does not do things in the background while not being active. (Your program has to be also derived from `Observer` for thsi, more on that [here](../wiki/Observer-Pattern "Observer Pattern"))

You can do all the finishing actions of your program here, for example freeing memory or resetting the program so it starts from a fresh state when you restate it (remember, the program instance never is destroyed, so if you use `new` anywhere in your code you might want to `delete` here)

### updateProgram
Usage in your program:
```C
void updateProgram(const float& rDeltaTime) override;
```

`updateProgram` is called every frame before `renderProgram` as long as the program is running. It gets passed the time in seconds that ellapsed since the last frame, so you can make things time dependent and not processing speed dependent.

This is the loop of your program, all logic that needs to run every frame should be called from here.

### renderProgram
Usage in your program:
```C
void renderProgram(Display& rDisplay) const override;
```

`renderProgram` is called every frame after `updateProgram` as long as the program is running. It gets passed the instance of [`Display`](../wiki/Rendering "Rendering") that is controlling the display of the ArduinoBoy.

Use it to draw anything that needs to be rendered on the screen.