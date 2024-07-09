Socially Distant is an up-coming open-source hacking game for PCs coming to Steam. This wiki contains API documentation as well as guides for contributing to or modding the game. This page explains how to properly set up a development environment for the game.

Socially Distant uses a custom game engine that uses the MonoGame framework as its high-level abstraction layer. This means that, if you have used Microsoft XNA or similar tools in the past, you'll be mostly familiar with the graphics API and other core APIs in the game's engine. That being said, we do some really fucking cursed things to MonoGame that are unique to Socially Distant's (and its engine's) needs, so do expect subtle (and, in some cases, major) differences between stock MonoGame.

## Getting started
Whether you just want to compile the game from source, want to contribute to the code, or want to mod the game, this is where it all starts.

### Checking out the correct branch
Depending on what you're planning to do, you will need to check out a different branch of the game's codebase. There are two branches you need to care about.

1. `devel`: This branch represents the **next** version of the game. If you're contributing to upstream, this is what you want to base your work on.
2. `master` - This represents the **current** version of the game, as released on Steam. If you're modding the game, or want to just compile from source, this is what you want.

> [!NOTE]
> On this repo, you will also find branches under `work/*`. These are branches for specific future features, and for changes destined for `devel` that have yet to become stable. These branches don't accept outside contributions, and you shouldn't treat them as stable.

> [!NOTE]
> You will always see a `work/VERSION` branch. This branch is maintained solely by Ritchie, and is the unstable version of `devel`. All contributions are rebased onto this branch before hitting any other.

Decide which branch you need, and:

```bash
git clone https://github.com/sociallydistantgame/sociallydistant sociallydistant
cd sociallydistant
git checkout <BRANCH_NAME>
```

### Required tools
Before you can build the game, you will need to install some required tools.

> [!WARNING]
> If you're on Linux or macOS, you are about to go through the nightmare of getting MonoGame's shader compiler to work. We'll try to help, but it will not be fun.

1. Install the latest `dotnet-sdk`. ...And your IDE or editor of choice.
2. Install Git.
3. Install and log into Steam. If you own the game on Steam, you'll be able to access Career Mode.
4. Install MGFXC (the MonoGame Effects Compiler): `dotnet tool install -g dotnet-mgfxc`

> [!WARNING]
> If you get asked to add the dotnet tools directory to your PATH, do it. Please don't be Ritchie and ignore the prompt for a week, not knowing why MGFXC can't be found.

### The Non-Windows People...
Of which Ritchie is one... need to do even more work or the game won't build.

1. Install Wine. Not Bottles, regular Wine. You can have both, but you need regular Wine. And it needs to be 64-bit. On Arch, that'll be `sudo pacman -S wine`.
2. Install Curl and 7-zip. On Arch, that's `sudo pacman -S curl` and `yay -S 7-zip-full`.
3. Install .NET SDK 3.1. For some reason MGFXC needs that.
4. Run the `mgfxc-wine-setup.sh` script in the repository root and `source ~/.profile`.
5. Hope like hell the stars aligned in just the right way for all of that to actually work.

### Building the game
This is the easy part.

```bash
cd src/SociallyDistant
dotnet run
```

That'll build the entire game and run it.

### Creating a Script Mod
If you can get the game to launch, you can also create a Script Mod. A Script Mod is a C# assembly that the game loads into its own AppDomain at runtime. Script Mods can be used to add custom content types to the game, inject additional functionality into the gameplay code, and modify the game's interface, all in a non-destructive way that doesn't require modifying the base executable.

In the repository root,

```
mkdir mod; cd mod
dotnet new sln
mkdir MyModProject
cd MyModProject; dotnet new classlib; cd ..
dotnet sln add MyModProject
dotnet sln add ../src/SociallyDistant
dotnet sln add ../src/SociallyDistant.Framework
```

You can then add your mod's project as a dependency to the SociallyDistant project to get the mod to be built alongside the game and copied to the output directory.

You'll also need to reference SociallyDistant.Framework from your mod project to access the game's API. Do not reference the game's executable project as you'll create a circular dependency.

You should then be able to open your mod's `.sln` file in your favorite IDE, and build/debug the game itself, and your mod will load.

To get the `ModuleManager` to find your mod, well.... you'll just need to start reading about the game's API. :) 