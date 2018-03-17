Vector2 is an implementation of a 2D `float` vector with some basic vector functionality. If you want to use it you need to paste
```C
#include "Vector2.h"
```
at the top of the file you want to use it in.

## Functions
Function | Effect
-- | --
`float magnitude() const` | returns the length of the vector (uses `sqrt()`)
`void normalize();` | normalizes the vector (makes it have the length 1) (uses magnitude())
`void rotate(const float& angle, const bool& deg)` | rotates the vector by the given angle. If `deg` is true, it interprets the given angle as degrees and converts it to radians before doing the calculation.

## Operators
Operator | Defined Types | Effect
-- | -- | --
`+` | `Vector2` | Adds two `Vector2` together and returns a new `Vector2`
`+=`| `Vector2` | Adds one `Vector2` to another (modifies the `Vector2` it is called on)
`*` | `Vector2, int, float`| Multiplies the `Vector2` it is called on with the given value and returns a new `Vector2`
`*=`| `Vector2, int, float` | Mutlipiles the `Vector2`it is called on with the given value (modifies the `Vector2` it is called on)