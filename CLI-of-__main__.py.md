Usage: `__main__.py (encode|decode) fname imagename [--key k] [--auto-resize]`  
When the `encode` command is used. `fname` is the file name of the data to be encoded, and `imagename` is the name of the image for the data to be encoded in.  
If it succeds, a image file called `encoded_`+`imagename` will apper *in the same folder* as the image file.  
(If the image file does not end in `

When the `decode` command is used, `fname` is the file name of the output file, if it already exists, the program will prompt you to ask if you want to overwrite the file.And `imagename` is the name of the image file with the encoded data.  
  
The `--key` option is to add a key to the image.You will have to use the same key to decode it correctly.

The `--auto-resize` option can be only used when `encode`ing. It resizes the image so the file can fit in.
  

Note: If the programs errors out, either because:
* the image is invaild
* the key is wrong
* some unforseen error  

then there will be a (maybe empty file) called `fname`.