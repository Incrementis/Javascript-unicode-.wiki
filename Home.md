# Welcome to the Javascript-unicode- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-semicolon-third-rule-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-global-variables-ex-var-/wiki)
***

Unicode comes with different encoding standards. These are

* **UTF-8**

* **UTF-16**

* **UTF-32**

* **UCS-2**
 
Before unicode, there was the **ANSI** standard which still can be used. **ANSI** it seems does not allow to employ more than one chosen language and its characters.

To adapt effectively **ANSI** or **UTF-8**, a file has to be safed with one of both properties. These options should be adjustable in an editor or else the editor shouldn´t be used.

Also there exists a **UTF-8 BOM**(byte order mark). BOM tells if a string is encoded in [big-endian or little-endian](http://www.cs.umd.edu/class/sum2003/cmsc311/Notes/Data/endian.html). An example shows the [picture by Richard Ishida, W3C](https://www.w3.org/International/questions/qa-byte-order-mark.en#bomwhat)<sup>1</sup> below:

![ERROR: No image was found!](https://www.w3.org/International/questions/images/bom.png)

The "**U +**" for every character identifies it as an unicode.

**UTF-8** is recommended, because the other unicode standards are either outdated or hard to handle for Javascript without using an extern library(For more information please read the sources!).

When unicode is appointed, it allows to use special characters like "_**ü**_", "_**Ä**_", "_**ö**_", etc. in or as variable names.


## Content
The project contains two folders:

1. "**ANSI**" folder contains the project files which have the **ANSI** property

2. "**UTF-8**" folder contains the project files which have the **UTF-8** without **BOM** property
 
### UTF-8 Folder

The user interaction part, after using the default input value, could look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No Image found!](https://github.com/Incrementis/Javascript-unicode-/blob/master/wiki_images/Figure1.jpg)

The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.


### ANSI Folder
The user interaction part, after using the default input value, could look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-unicode-/blob/master/wiki_images/Figure2.jpg)

Using unicode characters here will as expected not work! The characters are shown as questionmarks.

Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.


