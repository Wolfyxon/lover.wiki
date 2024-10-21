Lover is a command-line interface, which means it doesn't have a graphical interface and requires you to use the terminal.

# Project commands
Commands that will only work inside a Lover project.
You need to run your terminal (or enter the directory with `cd`) in your project's directory. 

See [setting up a project](https://github.com/Wolfyxon/lover/wiki/Getting-started#setting-up-a-project).

## Running
```
lover run
```
You can also pass arguments for your game if it uses them.
```
lover run idk --do-stuff
```

## Building
```
lover build [targets...]
```
For example:
```
lover build love
```
```
lover build linux win64 win32
```



# Global commands
Commands that work outside of projects.

## Target
Shows info or lists build targets.
```
lover target [target]
```
Example
```
lover target
```
```
lover target win64
```