Because the Arduino has verrylimited memory, storing Sprites (for example for text characters or menu icons) was not that straight foreward. Initially I wanted to store them as real bitmaps in a 2D array withone spot for each pixel that could be either `1` (LED is on) or `0` (LED is off):
```C
#define HEIGHT 8
#define WIDTH 8

byte sprite[HEIGHT][WIDTH] = {{0, 0, 0, 0, 0, 0, 0, 0},
                              {0, 0, 0, 0, 0, 1, 0, 0},
                              {0, 0, 0, 0, 1, 1, 0, 0},
                              {0, 0, 0, 1, 0, 1, 0, 0},
                              {0, 0, 0, 0, 0, 1, 0, 0},
                              {0, 0, 0, 0, 0, 1, 0, 0},
                              {0, 0, 0, 0, 0, 1, 0, 0},
                              {0, 0, 0, 0, 0, 0, 0, 0}};
```

However, this method really sucks up memory and if I wanted to have all 26 letters of the alphabet, I would have allready used 156% of the memory of the Arduino.

But because I am working with a 8x8 display, I figured out a good way to encode images using `byte`, which can store a number between 0 and 255 and consists of 8 bits.

Instead of using an array for each row, I compress each row into one byte by interpreting the row as the binary representation of a byte. (allthough it is read from left to right instead of from the right to the left - a row that is `{1, 0, 0, 0, 0, 0, 0, 0}` in the uncompressed format wil become `1` and not `128` in my compression. Don't ask me why, this is just how it turned out)

Using this method of compression on the bitmap from above, we get the following:
```C
#define HEIGHT 8

byte sprite[HEIGHT] = {0,32,48,40,32,32,32,0};
```

This uses much less memory, I could fit all 26 letters of the alphabet in about 10% of the system memory, however it makes working with the images a bit harder. To access single pixels, you have to do some bitwise operations now, using the following formular:
```
(sprite[row] >> col) & 1
```

This will give you either `1` or `0`, exactly what you need for a single pixel.