Rendering is done by the `Display` class.

It manages drawing, rendering and clearing the display. It is also the place where the pins for the rows and the columns of the display are defined.

If you are writing programs on top of my [`ArduinoBoyProgramm`](../blob/master/ArduinoBoy/ArduinoBoyProgram.h) class, you don't have to include it because it is allready included in that class. Otherwise you have to
```C
#include "Display.h"
```

In `ArduinoBoyProgram` the `renderProgram` function is called after `updateProgram`. Drawing to the screen and clearing the stored image is the last thing that happens in every frame.

## Functions
Function | Effect
-- | --
`void draw(const byte& col, const byte& row)` | sets the pixel at the given row and col to `1` if it is inside the screen
`void drawMapped(const byte& col, const byte& row, byte (*ptrMapFunction)(const byte&, const byte&))`| sets the pixel at the given row and col if it is inside the screen using a given function to determine the value the pixel should have. This function needs to take the current value of the row (the whole encoded row) and the number of the col that should be set and return an encoded value for the col (more on the encoding [here](../wiki/Sprites-and-Bitmaps))
`void setScreen(const byte image[HEIGHT])` | overwrites the current screen completely with the given encoded bitmap
`void clearDisplay()` | sets all pixels to 0
`void render() const` | renders the stored screen on the display