# **Using Pygafi (with GUI)**

<h3 align="center">
  <img src="https://github.com/LariVille/pygafi/assets/97411636/0cf01990-e320-4de0-98fc-5d677cdf0c50" alt="GUI Screenshot"/>

</h3>

***

## Before Starting:
* [Download Pygafi](https://github.com/LariVille/pygafi/releases)
* If you are on Linux you need realpath and sha256sum (mostly preinstalled on every Linux Distro)
> [!NOTE]
> The GUI version doesn’t require Python installed because it’s already compiled with Python libraries.

***

## Generate output files
### Get original output

First of all, you need a clean Super Mario Galaxy (2) file system using the unmodified version of the game.
(The content extracted from your ISO must be on a known file path).

Copy `diff_galaxy_og.bat/.sh` into `\DATA\files\` and run it. **(It needs be the original file system)**

> [!NOTE]
> If you are on Linux, run the command `chmod +x diff_galaxy_og.sh` to make it executable.

The operation could take a while.
> [!IMPORTANT]
> If you see `"An empty file was found: {file}. Ignored the file."` don't panic. Some files in the original Super Mario Galaxy (2) File System are empty, it won't modify the result.

At the end, it should generate a file called `output.ogfs` containing the hash of each file (SHA-256) with a path linked to it.

The operation is complete! (for file organisation, you can move `output.ogfs` into a known folder.)

***

### Get the modified output

After obtaining `output.ogfs`, it's time to generate another output file.
You'll need the modified file system from your Super Mario Galaxy (2) Rom-Hack.

Copy `diff_galaxy_modded.bat/.sh` into `\DATA\files\` and run it. **(It needs be the modified file system)**

> [!NOTE]
> If you are on Linux, run the command `chmod +x diff_galaxy_modded.sh` to make it executable.

The operation could take a while.
> [!IMPORTANT]
> If you see `"An empty file was found: {file}. Ignored the file."` don't panic. Some files in the original Super Mario Galaxy (2) File System are empty, it won't modify the result.

At the end, it should generate a file called `output.mgfs` containing the hash of each file (SHA-256) with a path linked to it.

The operation is complete! (for file organisation, you can move `output.mgfs` into a known folder.)

***

## Analyze output file differences

Launch `Pygafi GUI`

> [!NOTE]
> If you are on Linux, you may run the previous `chmod +x` command to make it executable.

Click on the first `browse` button and locate `output.ogfs` (or choose output1.txt if you are using a legacy output file).

The path of the file will appear next to it.
> [!WARNING]
> For now, you can't choose the output file by putting the path in the textbox, you need to locate it via the button.

Click on the second `browse` button and locate `output.mgfs` (or choose output2.txt if you are using a legacy output file)..

Then click on `Differ`. _(If you see any errors at this step, please report it in the [issues tab](https://github.com/LariVille/pygafi/issues))_

It will generate a file called `differed.txt`

Do not rename or move `differed.txt` until you finished using Pygafi.

***

## Extract modified data

Finally, make sure the modified file system is still connected to the device and click on the `Generate` button corresponding to your Operating system.

_(If you see any errors at this step, please report it in the [issues tab](https://github.com/LariVille/pygafi/issues))_

A folder called `GENERATED` will contain all the data extracted from the modified file system.

***