The `Text` class is used for displaying a `string` on the screen of the Arduino-Boy.

Because the resolution of the Arduino-Boy is so low, it can only show one character at once on the screen, so the `Text` class displays a `string` by scrolling through it at a variable speed.

If you want to use `Text` in your code, you have to paste 
```C
#include "Text.h"
```
at the top of the file you want to use it in.

## Functions
Function | Effect
-- | --
