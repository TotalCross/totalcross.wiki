# Compiling and Testing TotalCross Virtual Machine for Windows 7 or later

First things first, in order to compile a virtual machine for Windows desktop, one need to install the following requirements on your machine:

- [Visual Studio](visualstudio.microsoft.com) latest version;
- [Cmake](https://cmake.org/) 3.5.1 or later installed;
- [Visual Studio Code](visualstudio.microsoft.com) latest version.

Once you have all requirements installed will be able to build a TotalCross Virtual Machine, test and debug it on Visual Studio Code.

## Building the VM

In order to be able to start a change on the iOS VM, we need to generate the Visual Studio project that describes our VM (TCVM.sln). To do so, execute the following commands on you terminal:

- go to the project folder: `cd TotalCrossVM/vc2008`;
- generate TCVM project: `cmake ../ -G"Visual Studio 9 2008"`.

Next is building the `TCVM.dll` for this you'll need VSCode and the CMake Tools extension. For this first you need to set the toolchain to a `x86` one like on the image below:
![](https://imgur.com/YY3VvLV.png)

Then you set the target to `tcvm`:
![](https://imgur.com/PIjFkhi.png)

Lastly for the build press Build and your tcvm.dll will be ready to debug your applcation:
![](https://imgur.com/YLo5AaS.png)

Now we are able to develop new features and fix some bugs and Test on your Visual Studio Code.

## Testing the VM

Now that all the files are on To do the first step, let's clone our [TCSample repo](https://github.com/TotalCross/tc-sample). Edit it's pom.xml to generate the Windows application `platforms` tag (lines ~ 59-63).
```xml
- <platforms>
-    <platform>-android</platform>
-    <platform>-linux</platform>
-    <platform>-linux_arm</platform>
-    <platform>-win32</platform>
- </platforms>
```
Run `mvn package` and the tcz files will take place at `target\install\win32` folder.

```
win32
    ├── LitebaseLib.tcz
    ├── Material_Icons.tcz
    ├── Roboto Medium.tcz
    ├── TCBase.tcz
    ├── TCFont.tcz
    ├── TCSample.exe
    ├── TCSample.tcz
    ├── TCUI.tcz
    └── TCVM.dll
```
On your TotalCrossVM\build folder, copy all the files with the exception of `TCVM.dll` from the TCSample's `target\install\win32` folder.

On the TotalCross project on your VSCode go to the Run tab and create your launch.json file
![](https://imgur.com/npdLmQX.png)

Choose `C++ (Windows)` on the menu
![](https://imgur.com/8J0jV2P.png)

Doing this will create a `launch.json`. On it you have to change the program to the path to your exe on the build folder and the args to what you want ie.:
```json
    "program": "${workspaceFolder}/build/TCSample.exe",
    "args": ["/scr -1,-1,800,600"],
```

This would run your simulator for debug on 800x600, these parameters can be seen on our [Device Simulator Documentation](https://learn.totalcross.com/documentation/guides/device-simulator#screen-sizes-parameters). Now your app is ready to debug!