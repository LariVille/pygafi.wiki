# FAQ

***

_Q: What is Pygafi?_

A: Pygafi is a Python tool that helps you compare two file systems of the game Super Mario Galaxy (2) and lets you extract any changes made from the original files.

***

_Q: Does it work with other Wii games?_

A: The tool was originally designed for the Super Mario Galaxy (2) file system. However, it may also be compatible with file systems of other games. While I can’t guarantee 100% functionality, I encourage you to test it yourself.

TL;DR: Maybe, try it yourself and see.

***

_Q: When i'm generating an output file I get an [error saying that a file is empty and it was ignored](https://github.com/LariVille/pygafi/assets/97411636/5defef92-53a3-4d56-8cbc-c8a079583486), should I be concerned?_

A: No, it's totally normal, some files in the original Super Mario Galaxy (2) File System are empty, it won't modify the result.

***

_Q: When i'm trying to run the `.sh` files, it says access denied or no permission what should I do?_

A: You need to set the `.sh` files as an executable by entering chmod +x [name of the file].sh in the console. (Without the brackets)

***

_Q: Why is the output file so large?_

A: It depends on the path length:

![image_2024-04-16_150310411](https://github.com/LariVille/pygafi/assets/97411636/7673ec9a-6977-4ec9-a3c3-15f0ec8ab167)


***

_Q: How did you made the GUI?_

A: I used a [Figma](https://www.figma.com/) Design File with [Tkinter GUI Designer](https://github.com/ParthJadhav/Tkinter-Designer).

***

_Q: What does .ogfs and .mgfs mean?_

A: **O**riginal **G**alaxy **F**ile **S**ystem and **M**odified **G**alaxy **F**ile **S**ystem

***

_Q: How did you compile the GUI to an executable file?_

A: [PyInstaller](https://pyinstaller.org/).

***

_Q: When will you fix the [known bugs](https://github.com/LariVille/pygafi/wiki/Known-Bugs)?_

A: I'll do it when I will have some free time and motivation.

***

If you have any more questions you can go to the [issues tab](https://github.com/LariVille/pygafi/issues) with the `QUESTION` tag.