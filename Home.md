# Welcome to the Javascript-unicode- wiki!

Unicode comes with different encoding standards. These are

* **UTF-8**

* **UTF-16**

* **UTF-32**

* **UCS-2**
 
Before unicode there was the **ANSI** standard which can be still used. **ANSI** it seems does not allow more than one chosen language and its characters.

To use effectively **ANSI** or **UTF-8**, a file has to be safed with one of both properties. These options should be adjustable in an editor or else the editor shouldn´t be used.

Also there exists a **UTF-8 BOM**(byte order mark). BOM tells if a string is encoded in [big-endian or little-endian](http://www.cs.umd.edu/class/sum2003/cmsc311/Notes/Data/endian.html). An example shows the [picture by Richard Ishida, W3C](https://www.w3.org/International/questions/qa-byte-order-mark.en#bomwhat)<sup>1</sup> below:

![ERROR: No image was found!](https://www.w3.org/International/questions/images/bom.png)

The "**U +**" for every character identifies it as an unicode.

**UTF-8** is recommended, because the other unicode standards are either outdated or hard to handle for Javascript, without using an extern library.

When unicode is appointed, it allows to use special characters like "_**ü**_", "_**Ä**_", "_**ö**_", etc. in or as variable names.


## Content


STILL IN WORK!