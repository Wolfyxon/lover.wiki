# Commands
To build your project, run:
```
lover build [platforms...]
```
for example
``` 
lover build linux
```
```
lover build linux win32 win64
```
You can view all targets by using
```
lover target
```
# Support
You may need additional software to build some targets or include all of their features.

| Target           | Builds natively on    | Needed software | Optional software for all features | 
|------------------|-----------------------|-------------------------------|---------------------------------------|
| `linux`          | ✅ All platforms      | ✅ None                       | ✅ Fully featured                      |
| `win64`, `win32` | ✅ All platforms      | ✅ None                        | [RCEdit](Software#rcedit)             |
| `love`           | ✅ All platforms      | ✅ None                        | ✅ Fully featured                     |

## Building for Windows
The app itself will build and run the game properly, but to edit details of the EXE file (such as the icon), you will need [RCEdit](https://github.com/electron/rcedit) (and [Wine](https://www.winehq.org/) on Linux).

See [the software page](https://github.com/Wolfyxon/lover/wiki/Software#rcedit).

## Building for Linux on Windows
Unfortunately it's not currently possible to build the Linux AppImage on Windows natively. 
You may use [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) or a virtual machine and run Lover there.

This issue should be solved in future updates with the use of an alternative format.