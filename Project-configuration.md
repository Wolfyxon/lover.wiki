> [!NOTE]
> If you're looking for help with global Lover configuration, see [configuration](Configuration).

# Getting started
Project config is stored in `lover.toml` in the root directory of your project.
Lover uses the [TOML format](https://toml.io/) for configuration files as it's very simple.

## Examples
### Minimal required config
Your config must always include `name` under `[package]`.
```toml
[package]
name = "Cool Game"
```

### Bigger example
```toml
[package]
name = "EpicGame"
author = "Epic Person"
version = "1.0"
icon = "icon.png"

[paths]
exclude = ["debug"]

[build]
default = ["win64", "linux"]

```


# Fields
## package
`[package]` stores info about your game.
This field is required and must contain `name`.

- `name`: Name of your project
- `display_name`: Display name that appears in the task manager on Windows
- `description`: Short description of your project (currently unused) 
- `author`: You!
- `version`: Version of your project
- `icon`: Path to the icon image

```toml
[package]
name = "Cool Game"
description = "A cool game I made"
author = "Cool person"
version = "1.0"
icon = "icon.png"
```

## build
`[build]` contains settings of how the project is built.
> [!IMPORTANT]
> It's not the same as `[build]` in the global config. See [build in lover configuration](https://github.com/Wolfyxon/lover/wiki/Configuration#build).

- `default`: Default build targets, built when `lover build` is ran without any arguments.

```toml
[build]
default = ["love", "win64", "linux"]
```

## paths
`[paths]` stores locations to directories and files in your project required for Lover to work, as well as their configuration.

- `source`: Game's code with `main.lua`
- `build`: Temporary build files and exported project.
- `exclude`: Paths that should be excluded from the build. Glob patterns are supported.

```toml
[paths]
source = "src"
build = "build"
exclude = [
   "temp",
   "super-secret.txt",
   "*.bak"
]
```

You can also exclude a script from being included in the built game, by adding
```
---@lover:ignoreFile
```
to the top of it.

> [!WARNING]
> Never store any files in `build` and absolutely do not set it to your project's directory (for example `.`) or your code might be deleted. 
> This is a temporary folder meant only for build files.
>
> Lover has some basic config checking to prevent such situation, but you should still be careful.

## Env
`[env]` contains custom environment variables.

- `global`: Always applied
- `build`: Applied on build
- `run`: Applied on `lover run`

```toml
[env.global]
pants = "my pants" 

[env.run]
i = "am about to poop" 

[env.build]
i = "pooped"
```
[Learn more](Constants).

## Run
`[run]` contains test run settings.

- `default_args`: Default arguments given if none are specified after `lover run`

```toml
[run]
default_args = ["hi", "--mode=debug", "--scene=game"]
```