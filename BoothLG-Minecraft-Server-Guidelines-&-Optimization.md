_Note: We will destroy/clean up unfinished builds if they're cluttering up spawn or if they become obstructions for active players._

__Server rules are simple:__
1. SPAWN IS ON AN ISLAND
2. Please leave spawn island
3. A project is planned and in progress
4. If you find an area that you like, have a look around before settling to ensure that you're not overlapping another player
5. No Griefing
6. 0 tolerance, I have no patience for anything malicious and no warnings will be given
7. Pranks are acceptable but use reason, and if you make a mess be prepared to help clean it up
8. NO fire or explosion "pranks"
9. Lag machines DO count as griefing
---
## Optimization
Please follow each instruction carefully. This guide will hold your hand through the entire process and should take roughly 20 minutes to complete.
### Fabric
1. Ensure that you've downloaded and started the current version of Minecraft at least once, you don't need to load into a world but you must go to the main game menu at least once.
2. [Download and install Fabric](https://fabricmc.net/use/installer/) 
3. Run the installer and it will add an "installation version" to your Minecraft Launcher. You will now use that installation to run Minecraft any time you're joining the server

You CAN use this installation for other Vanilla servers and SSP playthroughs, but the Voice Chat feature will only work on servers WITH Simple Voice Chat installed  
### Allocating More Memory
1. Open your Minecraft Launcher and select "Installations" near the top left of the launcher
2. Hover over the Fabric installation that you just created and select the three dots "..." on the right, then select "edit"
3. Click on "more options", located under the resolution settings
4. Note the "-Xmx2G" characters at the beginning of the string in the bottom box, and change the "2" to an "8". _This changes the allocated RAM for Minecraft from 2GB to 8GB._
	- This guide is assuming a minimum of 16GB of system memory, if you have 8GB total system memory then you'll want to allocate "4" instead of "8". 
	- You can allocate up to half of the available system memory, but anything over 8GB has been known to cause issues on some systems.
## Mods
_Note: From this point forward, the guide is divided into segments: Optimization & QoL, Shader Support, Resources & Textures._

You MUST finish the optimization section in order to receive the benefits of this guide, but you can skip the others if you don't want shader support or if you have your own preferred textures.  
  
I do suggest that you take the time to look at the resources though, as they enhance the vanilla experience rather than trying to replace it.

**All links direct to Modrinth**
### Optimization & QoL
For each of the following mods, select "download", then be sure to select the current version (1.21.11 as of writing) of Minecraft and the "Fabric" platform (some mods are Fabric specific and don't require you to select the mod platform).
1. [https://modrinth.com/mod/alinlib](https://modrinth.com/mod/alinlib) ~ dependency
2. [https://modrinth.com/mod/alinperspective](https://modrinth.com/mod/alinperspective) ~ Camera QoL (press "F4" to enter third person mode with an unlocked camera
3. [https://modrinth.com/mod/badoptimizations](https://modrinth.com/mod/badoptimizations) ~ massive performance gains
4. [https://modrinth.com/mod/balm](https://modrinth.com/mod/balm) ~ dependency
5. [https://modrinth.com/mod/client-tweaks](https://modrinth.com/mod/client-tweaks) ~ QoL
6. [https://modrinth.com/mod/cloth-config](https://modrinth.com/mod/cloth-config) ~ dependency
7. [https://modrinth.com/mod/cubes-without-borders](https://modrinth.com/mod/cubes-without-borders) ~ borderless windowed mode
8. [https://modrinth.com/mod/fabric-api](https://modrinth.com/mod/fabric-api) ~ dependency
9. [https://modrinth.com/mod/fabric-language-kotlin](https://modrinth.com/mod/fabric-language-kotlin) ~ dependency
10. [https://modrinth.com/mod/facebar](https://modrinth.com/mod/facebar) ~ adds player heads to the player locator bar
11. [https://modrinth.com/mod/ferrite-core](https://modrinth.com/mod/ferrite-core) ~ memory optimization
12. [https://modrinth.com/mod/immediatelyfast](https://modrinth.com/mod/immediatelyfast) ~ rendering optimization
13. [https://modrinth.com/mod/libjf](https://modrinth.com/mod/libjf) ~ dependency
14. [https://modrinth.com/mod/lithium](https://modrinth.com/mod/lithium) ~ more performance gains
15. [https://modrinth.com/mod/modmenu](https://modrinth.com/mod/modmenu) ~ QoL Menu
16. [https://modrinth.com/mod/moreculling](https://modrinth.com/mod/moreculling) ~ more rendering optimization
17. [https://modrinth.com/mod/reeses-sodium-options](https://modrinth.com/mod/reeses-sodium-options) ~ QoL
18. [https://modrinth.com/mod/scalablelux](https://modrinth.com/mod/scalablelux) ~ light update optimization
19. [https://modrinth.com/mod/sodium](https://modrinth.com/mod/sodium) ~ massive performance gains
20. [https://modrinth.com/mod/sodium-extra](https://modrinth.com/mod/sodium-extra) ~ optimization+
21. [https://modrinth.com/mod/voxy](https://modrinth.com/mod/voxy) ~ render distance increase and optimization
	- In the settings you can adjust the render distance in chunks, for me 256 is stable with shaders and textures included, my game crashes at 512 with the same settings. If your game crashes, restart and bring the render distance down
22. [https://modrinth.com/plugin/simple-voice-chat](https://modrinth.com/plugin/simple-voice-chat) ~ SERVER SPECIFIC
	- proximity voice chat for the server
	- Even if you don't have a mic, I would suggest this mod if you're on the server as we generally speak in game rather than in a discord lobby
#### Installation
Navigate to your `Downloads` folder, or wherever you downloaded the above files, select them all and then right click and "copy" the files.  
  
Then type `%appdata%` into the file explorer address bar. Navigate to `.minecraft` then to `mods` and "paste" all of the mod files into this location.
### Shader Support
#### Shader Mods
1. [https://modrinth.com/mod/bettergrassify](https://modrinth.com/mod/bettergrassify) ~ better grass and snow
2. [https://modrinth.com/mod/continuity](https://modrinth.com/mod/continuity) ~ connected textures and some glass culling
3. [https://modrinth.com/mod/entity-model-features](https://modrinth.com/mod/entity-model-features) ~ custom entity models
4. [https://modrinth.com/mod/entitytexturefeatures](https://modrinth.com/mod/entitytexturefeatures) ~ custom entity textures
5. [https://modrinth.com/mod/iris](https://modrinth.com/mod/iris) ~ shader support
##### Installing Shader Mods
Navigate to your `Downloads` folder, or wherever you downloaded the above files, select them all and then right click and "copy" the files.  
  
Then type `%appdata%` into the file explorer address bar. Navigate to `.minecraft` then to `mods` and "paste" all of the shader files into this location.
#### Shader Pack
6. [https://modrinth.com/shader/mellow](https://modrinth.com/shader/mellow) ~ a versatile shader with multiple profiles for performance AND aesthetics
	- __Use the Iris version__
	- There are a lot of options available to mess with here, take your time, and if you need some suggestions feel free to ask me on stream ([https://twitch.tv/booth403](https://twitch.tv/booth403))
##### Installing Shader Pack
Navigate to your `Downloads` folder, or wherever you downloaded the above files, select them all and then right click and "copy" the files.  
  
Then type `%appdata%` into the file explorer address bar. Navigate to `.minecraft` then to `shaderpacks` and "paste" all of the shader files into this location.
#### Loading Shaders in Game
To load your shaders in game you need to launch Minecraft and navigate to "options", then "video settings", then "shader packs" on the left hand side. Select "Mellow Shader" and then "apply"
### Resources & Textures
#### Resource Mods
1. [https://modrinth.com/mod/optigui](https://modrinth.com/mod/optigui) ~ custom GUI effects
##### Resource Mod Installation
Navigate to your "Downloads" folder, or wherever you downloaded the above file, select it and then right click and "copy" the file.  
  
Then type `%appdata%` into the file explorer address bar. Navigate to `.minecraft` then to `mods` and "paste" the file to this location.
#### Resource Packs
A couple of the following packs are considered out of date, just choose the most recent version.
1. [https://modrinth.com/resourcepack/vanilla-exp](https://modrinth.com/resourcepack/vanilla-exp) 
2. [https://modrinth.com/resourcepack/3d-furnaces](https://modrinth.com/resourcepack/3d-furnaces)
3. [https://modrinth.com/resourcepack/3d-workbenches](https://modrinth.com/resourcepack/3d-workbenches)
4. [https://modrinth.com/resourcepack/actually-3d-ladders](https://modrinth.com/resourcepack/actually-3d-ladders)
5. [https://modrinth.com/resourcepack/dark-gui-exp](https://modrinth.com/resourcepack/dark-gui-exp)
6. [https://modrinth.com/resourcepack/fresh-animations?version=1.21.11](https://modrinth.com/resourcepack/fresh-animations?version=1.21.11)
7. [https://modrinth.com/resourcepack/fresh-animations-extensions](https://modrinth.com/resourcepack/fresh-animations-extensions)
8. [https://modrinth.com/resourcepack/recolourful-containers-gui-hud-dark](https://modrinth.com/resourcepack/recolourful-containers-gui-hud-dark)
9. [https://modrinth.com/resourcepack/theones-eating-animation-pack](https://modrinth.com/resourcepack/theones-eating-animation-pack)
##### Installing Resource Packs
Navigate to your "Downloads" folder, or wherever you downloaded the above files, select them all and then right click and "copy" the files.  
  
Then type `%appdata%` into the file explorer address bar. Navigate to `.minecraft` then to `resourcepacks` and "paste" all of the mod files into this location.
##### Loading Resource Packs In Game
To load your resource packs in game you need to launch Minecraft and navigate to "options", then "resource packs", select the pack you want to load at the BOTTOM of the list first and use the following screenshots to ensure that you're loading the resource packs in the correct order.

A few of the packs will say "this pack is broken…", select "yes" and it will load them anyways. They are up to date but the meta data has not been updated since the most recent release.

_Please ensure that your game matches the screenshots, resource packs must be loaded in order to avoid conflicts._
<img width="1600" height="893" alt="download" src="https://github.com/user-attachments/assets/e16ef02d-aed7-49ac-8146-e254d1106875" />
<img width="1600" height="895" alt="download" src="https://github.com/user-attachments/assets/5e3780ad-a109-4f47-b212-450a0789570c" />
## Closing Statements
I do not own, nor am I a part of the creation of any of the mods/assets. 

I am providing this guide in order to make optimizing Minecraft more accessible and to give my kids an entry into modding.

I take no responsibility if you bugger your system, there are a lot of options to tinker with here, DO NOT mess with anything that you don't understand, and always back up any config files prior to messing about with anything that you're not familiar with, if you don't know how to do that then you're probably not ready to touch those settings.

My system runs on a 5000 series R5 CPU with a 2070Super and 32GB of RAM, your milage may vary. As mentioned, be sure to test things out when making changes, take the time to play for a bit between changes and monitor your frame rate. There is a setting in the mod menu titled "extra" that lets you put up a few more things on screen if you don't like the F3 menu or want to toggle between different information sets.  

That's all folks, hopefully this helps you out, now go enjoy your game!