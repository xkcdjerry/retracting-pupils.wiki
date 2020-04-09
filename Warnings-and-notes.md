Notes
-----------
The `api.py` gives a minmal interface, but if you want more control / you want to write raw `bytes` to a image, you can look into `coder.py`

Warnings
--------------
Don't save the manipulated results to a `.jpg` `.jpeg` `.gif` or other lossy formats.  
This program manipulates the image pixel by pixel, so a lossy compression will make it break *spectacularly*.  
Use `.png` or `.bmp` files instead.  
(The \_\_main\_\_.py takes care of this, but it's *not* taken care of in the api)