
# Methods
```
    /**
     * RooCamera()
     * @param no Camera number (0, 1, 2, 3, etc.)
     */
    public RooCamera(int no)

```
```
    /**
     * getFrame()
     * returns a new frame from camera
     * @return Mat newFrame
     * @throws NullPointerException
     */
    public RooColorImage getFrame() throws NullPointerException
```
    public RooColorImage getFrame(int width, int height) throws NullPointerException
```
```
    /**
     * isCamOpen()
     * returns camera status
     * @return
     */
    public boolean isCamOpen() 
```

```
    /**
     * close()
     * call if cam is not needed anymore
     */
    public void close() 
```
```
    /**
     * finalize()
     * fool-proof method in case close() is not called
     */
    public void finalize()
```