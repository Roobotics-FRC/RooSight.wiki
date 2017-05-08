# Facts
**Type**: Public class

**Purpose**: Provide color/transformation utilities for images.

**Interface implemented/superclass**: N/A

**Availability**: Since Initial Release

# Methods
## `Roocolor(int r, int g, int b)` Constructor (Takes in integer values)
**Arguments**: `int r` - R channel color, `int g` - G channel color, `int b` - B channel color. (Takes in RGB)
```
    public RooColor(int r, int g, int b) {
```
## `RoolColor(Color color)` Constructor (Takes in a `Color` type)
**Argument**: `Color color` - a Color type.
```
    public RooColor(Color color)
```
## `toColor()` Casts to `Color` type
**Returns**: Returns the currrent `RooColor` to `Color` type.
```
    public Color toColor()
```
## `getScalar()` Gets `Scalar` value
**Returns**: Returns the scalar value contained in the current instance.
```
    public Scalar getScalar()
```

<hr>