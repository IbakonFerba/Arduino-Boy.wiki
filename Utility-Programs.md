On this page you can find the documentation for the external utility programs for this project.
- [Char Creator](#char-creator)
- [Icon Creator](#icon-creator)

# Char Creator
The Char Creator allows you to intuitively create text characters for displaying a `string` on the Arduino-Boy.

To run it, you need to open [CharCreator.pde](../blob/master/CharCreator/CharCreator.pde "Char Creator Processing Sketch") in [Processing](https://processing.org/ "Processing Homepage"), which is a java based programming environment.

When you run the sketch you will get an 8x8 window in which you can draw pixels with the **left mouse button**, erase pixels with the **right mouse button** and clear the whole canvas with **space**.
When you are happy with the character, press the key with the character that corresponds to the character you created.

The program will now create the code you need for the Arduino-Boy to be able display the character and copy it to your clipboard. It will look similar to this:
```C
ArduinoBoyChar('a', (byte[HEIGHT]){0,24,36,36,60,36,36,0}),
```

`'a'` is the actual character that corresponds with the sprite that you created, so if you want a character that doesn't exist on the keyboard, you can change it manually. The array that follows after the comma is the sprite in an encoded form, read on how the encoding works [here](example.com "Nothing here").

All you have to do now is paste it into the `ArduinoBoyChars` array in [Chars.h](/blob/master/ArduinoBoy/Chars.h).

Make sure you update the line 
```C
#define NUM_OF_CHARS
``` 
to the correct number of chars our you will get a compiler error.


# Icon Creator
