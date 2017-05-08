# Facts

**Type**: Public class

**Purpose**: Constructor for a RooImage that takes in an image in the format of an OpenCV Mat object.

**Interface implemented/superclass**: N/A

**Availability**: Since v1.0.1


# Methods

## `RooCamera()` Constructor
**Argument**: `int no` - Camera's assigned number in `/dev`, e.g. `/dev/cam0` has number `0`.
```
    /**
     * RooCamera()
     * @param no Camera number (0, 1, 2, 3, etc.)
     */
    public RooCamera(int no)

```

## `getFrame()` Returns a new frame from camera
**Returns**: A new camera frame of `Mat` type.
```
    /**
     * getFrame()
     * returns a new frame from camera
     * @return Mat newFrame
     * @throws NullPointerException
     */
    public RooColorImage getFrame() throws NullPointerException
```
## `getFrame(width, height)` Returns a new frame of specified size from camera
**Argument**: `int width` - width in pixels. `int height` - height in pixels. E.g. `width=1024` and `height=768` returns a frame of 1024x768.

**Returns**: A new camera frame of `Mat` type in specified size.
```
    public RooColorImage getFrame(int width, int height) throws NullPointerException
```
## `isCamOpen` - checks if camera is opened
**Returns**: A `boolean` value. `true` - camera is open. `false` - camera is closed.
```
    /**
     * isCamOpen()
     * returns camera status
     * @return
     */
    public boolean isCamOpen() 
```
## `close()` - closes the current camera instance
After calling `close()` the camera will be closed.
```
    /**
     * close()
     * call if cam is not needed anymore
     */
    public void close() 
```
## `finalize()` Destructor
The destructor calls `close()` in case the user didn't call `close()`.
```
    /**
     * finalize()
     * fool-proof method in case close() is not called
     */
    public void finalize()
```
<hr>