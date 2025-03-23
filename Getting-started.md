[Skip to project setup](#user-content-setting-up-a-project)

[Using Lover](https://github.com/Wolfyxon/lover/wiki/Using-Lover)

[Installation](https://github.com/Wolfyxon/lover/wiki/Installation)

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