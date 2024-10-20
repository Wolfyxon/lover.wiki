> [!NOTE]
> If you're looking for help with global Lover configuration, see [configuration](Configuration).

# Getting started
Project config is stored in `lover.toml` in the root directory of your project.
Lover uses the [TOML format](https://toml.io/) for configuration files as it's very simple.

## Essential parts
Your config must always include `name` under `[package]`.
```toml
[package]
name = "Cool Game"
```

# Fields
## package
`[package]` stores info about your game.
This field is required and must contain `name`.

- `name`: Name of your project
- `description`: Short description of your project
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

# build
`[build]` contains settings of how the project is built.
> [!IMPORTANT]
> It's not the same as `[build]` in the global config. See [build in lover configuration](https://github.com/Wolfyxon/lover/wiki/Configuration#build).

- `default`: Default build targets, built when `lover build` is ran without any arguments.

```toml
[build]
default = ["love", "win64", "linux"]
```

# directories
`[directories]` stores locations to directories in your project required for Lover to work.

- `source`: Game's code with `main.lua`
- `build`: Temporary build files and exported project.

```toml
[directories]
source = "src"
build = "build"
```

> [!WARNING]
> Never store any files in `build` and absolutely do not set it to your project's directory (for example `.`) or your code might be deleted. 
> This is a temporary folder meant only for build files.