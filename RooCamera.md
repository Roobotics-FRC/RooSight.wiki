
# Methods
```
    /**
     * RooCamera()
     * @param no Camera number (0, 1, 2, 3, etc.)
     */
    public RooCamera(int no) {
        cam = no;
        vc = new VideoCapture(no);
    }

```
```
    /**
     * getFrame()
     * returns a new frame from camera
     * @return Mat newFrame
     * @throws NullPointerException
     */
    public RooColorImage getFrame() throws NullPointerException {
        if(vc.isOpened()) {
            Mat currFrame = new Mat();
            vc.read(currFrame);

            return new RooColorImage(currFrame);
        } else {
            throw new NullPointerException();
        }
    }
```
```
    public RooColorImage getFrame(int width, int height) throws NullPointerException {
        if(vc.isOpened()) {
            Mat currFrame = new Mat();
            vc.read(currFrame);
            RooColorImage r = new RooColorImage(currFrame);
            r.resize(width, height);
            return r;
        } else {
            throw new NullPointerException();
        }
    }
```
```
    /**
     * isCamOpen()
     * returns camera status
     * @return
     */
    public boolean isCamOpen() {
        return vc.isOpened();
    }
```

```
    /**
     * close()
     * call if cam is not needed anymore
     */
    public void close() {
        // do house-keeping work
        vc.release();
    }
```
```
    /**
     * finalize()
     * fool-proof method in case close() is not called
     */
    public void finalize()
```