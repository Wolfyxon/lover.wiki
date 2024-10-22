If you use Linux, most of those packages should be available in your distribution's package manager
```
sudo apt install package
```
```
sudo pacman -S package
```
```
sudo dnf install package
```

# Run time
Software for testing your project.
## Love2D
Required to run your project and the exported `.love` file.

[Manual download](https://love2d.org/)

## Luac from Lua
Luac is needed for checking the validity of your scripts. It's packaged with Lua.

It's useful, but not required to run or build your game, as it can simply skip the checking process.

[Manual download](https://sourceforge.net/projects/luabinaries/files/5.4.2/Tools%20Executables/)

# Build time
Software for building your project.

## AppImageTool
Required to build the Linux `.AppImage`.

[Manual download](https://github.com/AppImage/appimagetool/releases)
[AUR](https://aur.archlinux.org/packages/appimagetool-bin)

## RCEdit
Used for applying info to EXE files.

In future this will most likely be replaced by an internal Lover feature.

[Download](https://github.com/electron/rcedit/releases/latest)

> [!IMPORTANT]
> Unless you put RCEdit in a executable directory or modified your `PATH` variable, please add the RCEdit's location to the [Lover config file](https://github.com/Wolfyxon/lover/wiki/Configuration#software)
```toml
[software]
rcedit = "whatever/somewhere/rcedit"
```

## Wine
(Only required for Linux)

Required to run RCEdit as it's only a Windows program.

Also see ['failed to commit changes' on the troubleshooting page](https://github.com/Wolfyxon/lover/wiki/Troubleshooting#failed-to-commit-changes-when-building-for-windows). You may encounter issues in RCEdit.

<!--
## DevkitPro
> [!NOTE]
> Lover also supports the [LovePotion Bundler](https://bundle.lovebrew.org/) which will handle everything for you
> without the need of **DevkitPro**, just the internet connection.
> 
> However it's not guaranteed that this service will always be online. Please check if you can connect to https://bundle.lovebrew.org/
> before submitting an issue.
> Also check [the official LovePotion Discord server](https://discord.gg/FTuAk8RzZ8) if there are any current problems.

To install DevkitPro, please read https://devkitpro.org/wiki/Getting_Started.

### Nintendo 3DS tools
#### tex3ds
- `tex3ds`
- `mkbcfnt`
#### 3dstools
- `3dsxtool`
- `smdhtool`
-->

# OS
Lover is officially supported on **Windows** and **Linux**, but it technically should work on other platforms, if compiled from source.

If you own an unsupported platform and are willing to test and maintain Lover support, I'd highly appreciate that!