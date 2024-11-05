[Skip to project setup](#user-content-setting-up-a-project)

[Using Lover](https://github.com/Wolfyxon/lover/wiki/Using-Lover)

# Installation
First, [download the latest release](https://github.com/Wolfyxon/lover/releases/latest) or build Lover from source.

Also [check if your OS and CPU architecture is supported](https://github.com/Wolfyxon/lover/#lover-tool).
If it's not and you're willing to test it, [open an issue](https://github.com/Wolfyxon/lover/issues).

## Linux
Give the `lover` binary execution perms:
```
chmod +x path/to/lover
```
#### Adding to a executable directory
Put `lover` in any directory that's present in your `PATH` environment variable.

It's `/bin` for default (you'll need root permissions to add lover there), but you can also add more directories by modifying your `.bashrc` file. 
Simply add:
```bash
export PATH="/whatever/idk:$PATH"
```
for example:
```bash
export PATH="/home/coolperson/.local/bin:$PATH"
```

## Windows
TODO!

# Setting up a project
## New
Open the terminal in a directory where you keep your projects, then run:
```
lover new NameOfYourProject
```
This will create a template directory with a ready config, structure and a few template files.

## Existing
Simply create a `lover.toml` file in your project's directory, then follow
[project configuration](Project-configuration) to set it up.

### Structure
Lover for default interprets the file structure like this:
```
Project
|_ src
   |_ main.lua
   |_ (other stuff)...

|_ build
  |_ (temporary files and exported game)...

|_ lover.toml
```
if you want your project structure to be different, modify your `lover.toml`:
```toml
[directories]
source = "path/to/source/code" # if the source code is in the same directory, use "."
build = "path/to/build/files"
```
Refer to [project configuration](Project-configuration) for more details.

# Installing required software
Please see the [software page](Software).

# Running your game
After you're done, you can finally test your game!
```
lover run
```

To see how to build your game, see [building](Building).