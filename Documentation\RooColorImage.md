# Facts
**Type**: Public class

**Purpose**: Representation of a color image.

**Interface implemented/superclass**: RooImage

**Availability**: Since Initial Release

# Methods

## Constructor - takes in image in `byte` array
```
    public RooColorImage(byte[] bytes) throws IOException
```
## Constructor - takes in file path
```
    public RooColorImage(String filePath)
```
## Constructor - takes in image in `Mat` type
```
    public RooColorImage(Mat image)
```
## Constructor - takes in image in `RooSerializableImage` type
```
    public RooColorImage(RooSerializableImage image) throws IOException
```
## `resizeByteArray()` Resizes and returns an image in byte array
```
    public byte[] resizeByteArray(int width, int height, byte[] src) throws IOException
```
## `hslThreshold()` Adjust HSL Threshold
```
    public RooBinaryImage hslThreshold(int hMin, int hMax, int lMin, int lMax, int sMin, int sMax)
```
## `hsvThreshold()` Adjust HSV Threshold
```
    public RooBinaryImage hsvThreshold(int hMin, int hMax, int sMin, int sMax, int vMin, int vMax)
```
## `rgbThreshold()` Adjust RGB Threshold
```
    public RooBinaryImage rgbThreshold(int rMin, int rMax, int gMin, int gMax, int bMin, int bMax)
```
## `drawContour()` Draws contour in image
```
    public void drawContour(RooContour contour, RooColor color, int thickness)
```
## `drawContrours()` Draws contour lines in image
```
    public void drawContours(RooContour[] contours, RooColor color, int thickness)
```
## `drawMarker()` Draws a marker
```
    public void drawMarker(RooPoint point, RooColor color, int size, int thickness, int type)
```
## `markContour()` Marks a contour
```
    public void markContour(RooContour contour, RooColor color, int thickness)
```
## `markcontours()` Marks multiple contours
```
    public void markContours(RooContour[] contours, RooColor color, int thickness)
```
## `drawRect()` Draws a Rectangle
```
    public void drawRect(RooPoint point1, RooPoint point2, RooColor color, int thickness)
```
## `drawCircle()` Draws a circle
```
    public void drawCircle(RooPoint center, int radius, RooColor color, int thickness)
```
## `drawLine()` Draws a line
```
    public void drawLine(RooPoint point1, RooPoint point2, RooColor color, int thickness)
```
## `drawPolygon()` Draws a polygon
```
    public void drawPolygon(RooPolygon polygon, RooColor color, int thickness)
```
## `drawPoint()` Draws a point
```
    public void drawPoint(RooPoint point, RooColor color, int thickness)
```
## `drawPoints()` Draws points
```
    public void drawPoints(RooPoint[] points, RooColor color, int thickness)
```
## `drawPolygons()` Draws many polygons
```
    public void drawPolygons(RooPolygon[] polygons, RooColor color, int thickness)
```
## `drawRect()` Draws a rectangle with specified dimensions
```
    public void drawRect(int x, int y, int width, int height, RooColor color, int thickness)
```
<hr>