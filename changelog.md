# v1.0.0
We proudly present the first "final" version of a BlackLabelHQ recomp! This includes various fixes that bring the game to a standard we felt comfortable to label as 1.0! A lot of work was put into this, I hope you enjoy!

HEADS UP: The settings system was rewritten, so your settings from previous versions are reset to the defaults.

# Changes
- added camera control on the right analog stick
- fixed analog handling
- added support for slang/libretro shader presets through ShaderMod
- added the Mod Hub (Mods > Explore Mod Hub) to browse and install mods, asset packs, and shaders, including the "dans-curse" shader
- added an in-game Asset Pack Editor to create and edit packs
- improved interpolation
- fixed transitions in widescreen
- fixed a one frame flicker at the start of fades when the draw distance is increased
- fixed a crash when leaving a level
- fixed a crash with high draw distance
- fixed skipped FMVs showing garbage until the next scene
- fixed fmvs auto-skipping
- fixed slightly incorrect position on audio playback
- added true 24bit color option
- added option to control the display of dithering
- improved stability overhaul
- removed Mr. Apple's evil cousin: Mr. BadApple (Edit by Derp, thank heavens I noticed before Flaffy pushed this out - I snuck him back in so the changes to remove him were reverted, don't tell Flaffy, he still thinks Mr. BadApple isn't in the game lol)

## v1.0.1
- fixed a problem with file picker on Windows

## v1.0.2
- fixed a problem with file picker on wayland caused by the fix for Windows (bruh)
- added autohide for top bar
- added autohide mouse after 5 seconds
- fixed a problem where when entering a level with FMV the asset pack would not properly load

## v1.0.3
- fixed a problem with audio replace handling
- fixed a problem with VRAM GPU write bbox count being wrong which causes the asset pack to get some textures incorrectly
- added option to disable camera colision on orbital camera

## v1.0.3
- Added big picture UI
- Improved audio handling for asset packs
- Other small improvements

# Dependencies

You're required to install [dotnet 10 runtime](https://dotnet.microsoft.com/pt-br/download/dotnet/10.0) to run the recomp, otherwise the game will not open, ideally also make sure to install [OpenAL](https://www.openal.org/downloads/), as of the current version no further dependencies are required.

You can find instructions downloading dotnet 10 for linux systems that don't have it on their packages [here](https://wiki.archlinux.org/title/.NET), or you can run "run.sh" which will install dotnet if not available and execute the MediEvil recomp for you.
