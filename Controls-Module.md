## Controls Environment Variables
`SCE_CTRL_CROSS` - Key CROSS value in u32 format for Controls functions.

`SCE_CTRL_SQUARE` - Key SQUARE value in u32 format for Controls functions.

`SCE_CTRL_CIRCLE` - Key CIRCLE value in u32 format for Controls functions.

`SCE_CTRL_TRIANGLE` - Key TRIANGLE value in u32 format for Controls functions.

`SCE_CTRL_START` - Key START value in u32 format for Controls functions.

`SCE_CTRL_SELECT` - Key SELECT value in u32 format for Controls functions.

`SCE_CTRL_RTRIGGER` - Key RIGHT TRIGGER value in u32 format for Controls functions.

`SCE_CTRL_LTRIGGER` - Key LEFT TRIGGER value in u32 format for Controls functions.

`SCE_CTRL_UP` - Key UP value in u32 format for Controls functions.

`SCE_CTRL_DOWN` - Key DOWN value in u32 format for Controls functions.

`SCE_CTRL_LEFT` - Key LEFT value in u32 format for Controls functions.

`SCE_CTRL_RIGHT` - Key RIGHT value in u32 format for Controls functions.

`SCE_TOUCH_PORT_FRONT` - Key TOUCH FRONT value in u32 format for Controls functions.

`SCE_TOUCH_PORT_BACK` - Key TOUCH BACK value in u32 format for Controls functions.

## Controls Functions
**u32 Controls.read(void)** - Read controls input.

Sample usage: pad = Controls.read()

***

**bool Controls.check(u32 controls,u32 button)** - Check if a button is pressed.

Sample usage: if (Controls.check(Controls.read(),KEY_A)) then ... end

***

**int,int Controls.readLeftAnalog(void)** - Get X,Y position of Left Analog.

Sample usage: x,y = Controls.readLeftAnalog()

***

**int,int Controls.readRightAnalog(void)** - Get X,Y position of Right Analog.

Sample usage: x,y = Controls.readRightAnalog()

***

**int,int Controls.readTouch(u32 touch, void or int number)** - Get X,Y position of touchscreen pixel.

Sample usage: 

x,y = Controls.readTouch(SCE_TOUCH_PORT_FRONT)
x2,y2 = Controls.readTouch(SCE_TOUCH_PORT_FRONT,2)