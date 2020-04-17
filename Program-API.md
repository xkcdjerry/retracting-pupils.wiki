image.py
-------------
```
class RGBImage:
    def __init__(self, fname: str):
        ..loads image fname..

    def __setitem__(self, xy, val):
        ..same as PIL.Image.Image.putpixel..

    def __getitem__(self, xy):
        ..same as PIL.Image.Image.getpixel..

    def get(self, n):
        ..get the n th pixel, counting left to right and up to down..

    def set(self, n, val):
        ..set the n th pixel to val, counting left to right and up to down..

    def save(self, fname):
        ..saves self to fname..

    def resize(self, size):
        ..resize self.img to size...

    @property
    def height(self):
        ..return self.height..

    @property
    def width(self):
        ..return self.width..
```

coder.py
----------
```
lass ImageFile:
    def __init__(self, img: image.RGBImage):
        ..init self with img..

    def seek(self, pos):
        ...set pos...

    def tell(self):
        ...return pos...

    def write(self, b):
        ...write b into the image...

    def read(self, n):
        ..return the results of reading n bytes (this may be garbage, it does not zero all of the cells for you)..

    @property
    def size(self):
        ..return the bytes that can be fitted into the image..


class EncodedImageFile(ImageFile):
    def __init__(self, img, key: int):
        ..init self with img and key(A wrong key does not raise an error, it simply reads garbange)...
    ..(Same API as ImageFile)..
```

protocol.py
---------------
(To be continued)

api.py
--------------
(To be continued)