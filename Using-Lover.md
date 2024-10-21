Lover is a command-line interface, which means it doesn't have a graphical interface and requires you to use the terminal.

# Project commands
Commands that will only work inside a Lover project.
You need to run your terminal (or enter the directory with `cd`) in your project's directory. 

See [setting up a project](https://github.com/Wolfyxon/lover/wiki/Getting-started#setting-up-a-project).

## `run`
```
lover run
```
You can also pass arguments for your game if it uses them.
```
lover run idk --do-stuff
```

## `build`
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

See the [target command](https://github.com/Wolfyxon/lover/wiki/Using-Lover/_edit#target).

# Global commands
Commands that work outside of projects.

## `help`
Lists or shows usage of a command.

```
lover help [command]
```
Example
```
lover help
```
```
lover help build
```

## `target`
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

## `dep`
Shows info or lists downloadable dependencies.

```
lover dep [dependency]
```
Example
```
lover dep
```
```
lover dep love-linux
```
