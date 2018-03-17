The `Text` class is used for displaying a `string` on the screen of the Arduino-Boy.

Because the resolution of the Arduino-Boy is so low, it can only show one character at once on the screen, so the `Text` class displays a `string` by scrolling through it at a variable speed.

Currently it is not case sensitive and treats all characters as lowercase, but you can change that by changing line 26 in [Text.ino](../blob/master/ArduinoBoy/Text.ino) from
```C
char c = tolower(m_text.charAt(rC));
```
to
```C
char c = m_text.charAt(rC);
```

If you want to use `Text` in your code, you have to paste 
```C
#include "Text.h"
```
at the top of the file you want to use it in.

## Functions
Function | Effect
-- | --
`void setText(const String text)` | resets the text with the given `string` without changing the scroll speed (default is `8`)
`void setText(const String text, const float& rScrollSpeed)` | resets the text with the given `string` and the given scroll speed
`void scrollText(const float& rDeltaTime)` | updates the scrolling animation time depended (the time since the last frame has to be passed in)
`void drawText(Display& rDisp)` | draws the text to the screen