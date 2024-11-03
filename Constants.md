> [!WARNING]
> This feature is still in development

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
- `LOVER_VERSION`
- `LOVER_NAME`
- `LOVER_AUTHOR`
- `LOVER_DESCRIPTION`