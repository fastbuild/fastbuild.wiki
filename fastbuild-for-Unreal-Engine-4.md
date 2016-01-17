There's been a bit of interest in all the steps required to get fastbuild to compile Unreal Engine 4, so I've put this page together with all the steps required. For reference I'm using the unmodified 4.10 branch from GitHub, and unmodified v0.88 fastbuild.

These are just the basic steps to get it building. A lot of improvements can be made.

# Setting up FASTBuild

Due to how fastbuild works you can pretty much place it where you want. I keep mine within the engine, with the following file structure.
* UE4
* * Engine
* * * Extras
* * * * FASTBuild
* * * * * FBuild.exe
* * * * * SDK 

Inside your SDK, setup junction lines to your Windows SDK folder, as well as your Visual Studio 2015 folder.

# Modifying the Engine

There are a few files we need to modify, these are:
- ActionGraph.cs
- BuildConfiguration.cs
- UEBuildPlatform.cs
- UEBuildWindows.cs

We also need to add a new file to generate a BFF file from the provided actions list. For this, I'm only going to focus on the Windows platform.

### UEBuildPlatform.cs

In IUEBuildPlatform, add a new function
```
bool CanUseFastbuild();
```

In UEBuildPlatform, add a new function
```
public virtual bool CanUseFastbuild() { return false; }
```

### UEBuildWindows.cs

In WindowsPlatform, add a new function
```
public override bool CanUseFastbuild() { return true; }
```

### ActionGraph.cs

In ActionGraph::ExecuteActions, add the following bit of code. I've added it between the check for XGE and Distcc.

```
if (!bUsedXGE && BuildConfiguration.bAllowFastbuild) 
{
	ExecutorName = "Fastbuild";
	Result = FastBuild.ExecuteActions (ActionsToExecute);
	// don't do local compilation
	bUsedXGE = true;
}
```

### BuildConfiguration.cs

Near similar lines for Distcc/SNDBS, add:
```
[XmlConfig]
public static bool bAllowFastbuild;
```

Inside LoadDefaults(), set

```
bAllowFastbuild = true;
```

Also, near the bottom of LoadDefaults(), add:

```
bUsePCHFiles= false; //This is only temporary and will be removed once bff support is added.
```

Inside ValidateConfiguration(), add

```
if (!BuildPlatform.CanUseFastbuild()) 
{
	bAllowFastbuild = false;
}
```

### FastBuild.cs

**NOTE: This is only a preliminary version to show the basics, a much more neater version is coming by next week (24/01/2016). If you're not in a rush, wait until that one!**

This version of the BFF generation code only works on Windows platform using Visual Studio 2015. It does not yet support precompiled headers.

For now, copying how UnrealBuildTool/System/SNDBS.cs is implemented will get you most of the way. Instead of constructing a .bat, you just need to construct a .bff.


# Fixing Compilation Errors

Unreal has a fair few compilation errors which need to be resolved before using FASTBuild with certain settings. Most of them are include issues, so Whether or not you hit them depends on your project as the unity build system covers many of them up. 
Other issues include a (apparently unreported) bug with how VC++ compiles from preprocessed source, which becomes apparent when forcing Warnings as Errors on.