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

Currently the Linux AppImage is only able to be built on Linux, as `appimagetool` is only available there.
In future updates, all targets should be fully featured on all platforms. 

| Target           | Natively available on | Builds without extra software | Fully featured without extra software | 
|------------------|-----------------------|-------------------------------|---------------------------------------|
| `linux`          | Linux                 | ✅                            | ✅                                     |
| `win64`, `win32` | Linux, Windows        | ✅                            | ❌                                     |
| `love`           | Linux, Windows        | ✅                            | ✅                                     |
