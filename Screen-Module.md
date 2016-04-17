**void Screen.initBlend(void)** - Init drawing phase.

Sample usage: `Screen.initBlend()`

***

**void Screen.termBlend(void)** - Term drawing phase.

Sample usage: `Screen.termBlend()`

***

**void Screen.flip(void)** - Flip screen.

Sample usage: `Screen.flip()`

***

**void Screen.debugPrint(float x, float y, string text, u32 color)** - Write a string on screen.

Sample usage: `Screen.debugPrint(0, 0, "Hello World", Color.new(255,255,255))`

***

**void Screen.clear()** - Clear screen.

Sample usage: `Screen.clear()`

***

**void Screen.fillRect(float x1, float x2, float w, float h, u32 color)** - Draw a rectangle.

Sample usage: `Screen.fillRect(5, 20, 50, 50, Color.new(255,0,0))`

***

**void Screen.drawLine(float x1, float x2, float y1, float y2, u32 color)** - Draw a line.

Sample usage: `Screen.drawLine(5, 20, 5, 40, Color.new(255,0,0))`

***

**void Screen.drawPixel(float x, float y, u32 color)** - Draw a pixel.

Sample usage: `Screen.drawPixel(5, 5, Color.new(255,0,0))`

***

**void Screen.fillCircle(float x, float y, float radius, u32 color)** - Draw a circle.

Sample usage: `Screen.fillCircle(5, 5, 1, Color.new(255,0,0))`

***

**u32 Screen.loadImage(string file)** - Load a JPG/PNG/BMP image.

Sample usage: `image = Screen.loadImage("cache0:/image.jpg")`

***

**void Screen.drawImage(float x, float y, u32 image)** - Draw a loaded image.

Sample usage: `Screen.drawImage(10, 10, image)`

***

**void Screen.drawPartialImage(float x, float y, int img_x, int img_y, int width, int height, u32 image)** - Draw a part of a loaded image.

Sample usage: `Screen.drawPartialImage(10, 10, 5, 5, 50, 50, image)`

***

**void Screen.drawRotateImage(float x, float y, float radius, u32 image)** - Draw a rotated image.

Sample usage: `Screen.drawRotateImage(10, 10, 2.5, image)`

***

**void Screen.drawScaleImage(float x, float y, float x_scale, float y_scale, u32 image)** - Draw a scaled image.

Sample usage: `Screen.drawScaleImage(10, 10, 2.5, 2.5, image)`

***

**void Screen.drawImageExtended(float x, float y, int img_x, int_img_y, int width, int height, float x_scale, float y_scale, u32 image)** - Draw a partial scaled image.

Sample usage: `Screen.drawScaleImage(10, 10, 2.5, 2.5, image)`

***

**u32 Screen.createImage(int width, int height)** - Create an empty image.

Sample usage:img = `Screen.createImage(10, 10)`

***

**u32 Screen.getImageWidth(u32 image)** - Get width of a loaded image.

Sample usage:width = `Screen.getImageWidth(image)`

***

**u32 Screen.getImageHeight(u32 image)** - Get height of a loaded image.

Sample usage:height = `Screen.getImageHeight(image)`

***

**void Screen.freeImage(u32 image)** - Free an image.

Sample usage: `Screen.freeImage(image)`

***

**int Screen.getFramerate()** - Returns current refresh rate for screen.

Sample usage: `fps = Screen.getFramerate()`