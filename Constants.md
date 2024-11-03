> [!WARNING]
> This feature is still in development and is not implemented until `1.2`

When your game is ran or build with Lover, you may access certain constants like the game's name or version defined in `lover.toml`.

## Usage
Use the `os.getenv` function.

For example
```lua
local name = os.getenv("LOVER_NAME")
local author = os.getenv("LOVER_AUTHOR")
local version = os.getenv("LOVER_VERSION")

print(name, "by", author)
print("Version:", version)
```

## Available constants
- `LOVER_VERSION`: Version of your game
- `LOVER_NAME`: Name of your game
- `LOVER_AUTHOR`: You
- `LOVER_DESCRIPTION`: Description of your game

## How it works?
### In testing
When you run `lover run`, all constants are passed to the `love` process as environment variables.

### In production
Environment variables cannot be modified when the process is running, so when your game is built, an extra piece of code is injected into it containing a table with all constants and the `os.getenv` function is modified to first look into that table before checking the actual env variables.

You can preview it by running
```
lover module
```