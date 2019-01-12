## To set up your plugin you have to follow these steps:

### If you installed it from the marketplace, start at [step 6](#6).

Prerequisites: Setup your environment so that you can build a C++ UE4 project

1. Create a new **C++** project
2. Create a folder named `Plugins` in the root of your new project (see below)
3. Clone the repo into the plugins folder, so that you get `Plugins/QuickCommands`

Your project folder should look like this:

```
ProjectName
    \.vs
    \Binaries
    \Config
    \Content
    \Intermediate
    \Source
    \Plugins
        \QuickCommands
    \ProjectName.sln
    \ProjectName.uproject
```
  
4. Open the .uproject and it should prompt you to rebuild the plugin
5. Hopefully the build succeeds!
***
<a name="6"></a>

6. Configure the location of the file you want to use in editor preferences.
![example settings](https://github.com/AndrisBorbas/QuickCommands/blob/master/Resources/examplesettings.PNG?raw=true)
7. Create the file at the location you specified with the name you specified.
Here is an example file content:
```
HighResShot 4

stat fps
stat unit
stat Engine
stat Game
stat Memory

slomo 1
slomo .1
ShowCollision
ToggleDebugCamera
p.NetShowCorrections 1
p.NetShowCorrections 0

t.maxfps 60
t.maxfps 300
r.shadow.maxresolution 4096
r.shadow.maxresolution 1024
r.Streaming.PoolSize 8000
r.Streaming.Poolsize 6000
r.Streaming.Poolsize 4000
r.Streaming.Poolsize 2000
r.Streaming.Poolsize 1000
```
8. You have to close and reopen the QuickCommands window to make it refresh from your file.