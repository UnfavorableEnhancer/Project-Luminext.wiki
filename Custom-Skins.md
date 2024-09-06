Skins is the main concept of the Project Luminext, they contain all assets which define game visual and musical appearance, which includes: blocks/squares textures, sound effects, music, video, background scenery and etc. 

Skins are made in build-in *skin editor* and then exported into '.skn' formatted file, which can be easily shared between everyone.

*Skin making templates archive, which contains all skin textures templates and custom background scenery example can be downloaded here:*
[luminext_skin_templates.zip](https://github.com/user-attachments/files/16909216/luminext_skin_templates.zip)

The following wiki article explains some advanced concepts of skin making, which can make your skin more complex and cool!

** **
## Making animated textures

Several textures including:
+ Red/white/green/purple blocks
+ Block deletion animation
+ Red/white/green/purple special blocks
+ Chain/merge/wipe/laser/multi/dark special blocks
+ Red/white/green/purple squares

Can be animated by importing horizontal sprite sheet image into them.
The amount of frames this animation will contain is calculated like this:
*Amount of frames = Imported image length / Imported image heigth*

You can change FPS of regular blocks and squares animations by changing numbers in frames below:
![animation1](https://github.com/user-attachments/assets/ef67121e-dac6-44d8-a2a2-755ef97aef6f)

***And then you must reimport image in order to update animation FPS!***

Regular blocks and squares animations are played in sync with music beat and timeline movement. You can change animation timing with blocks animation field, the following patterns are avaiable:
- "Each beat" = Animations would play on each music beat (or when timeline passes 2 blocks)
- "Each 2 beats" = Animations would play on each second music beat (or when timeline passes 4 blocks)
- "Each bar" = Animations would play when timeline reaches half of the field
- "Each half-beat" = Animations would play on each half of music beat (basically when timeline passes each block)
- "Color order" = Animations would play on each music beat in this order: Red -> White -> Green -> Purple -> Red
- "Looping" = Animations would play independently of music and just loop infinitely

All special blocks animations are played on each music bar pass and this behaviour couldn't be changed.

** **
## Video support

Project Luminext supports three video formats to be used as skin background: ".mp4" (h264 only), ".webm" (VP9 and VP8) and ".ogv".

".mp4" or ".webm" video files are recommended to be used, since both formats provide pretty good quality with low space cost and can be easily optimized with extrenal tools.

Using ".ogv" video files is not recommended, since Theora codec is very unefficient and very hard to work with nowadays.

If you need to convert video file from other format, the good video convertion tool is [HandBrake](https://handbrake.fr/) which is free and easy to use.

** **
## Custom background scenery

Game supports loading custom scene from godot '.pck' file and use it as background. This allows to make complex in-engine animations and even do some cool stuff with scripts.

### Getting started

If you want to create custom background scenery, you would need to download and install Godot 4.3 (without C# support) here: https://godotengine.org/download

*Also for the first time it's recommended to download modding assets archive above as it contains custom background scenery example project, which makes things way easier to understand!*

You also need to know some basic stuff about godot workflow and how to create animations in it. So check out official docs here:
+ https://docs.godotengine.org/en/stable/getting_started/introduction/first_look_at_the_editor.html - Editor first look
+ https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html - About nodes and scenes
+ https://docs.godotengine.org/en/stable/tutorials/animation/introduction.html - Animation basics

Then you create new godot project and create and save new scene inside. You can add any nodes you want to have here.
***Your scene must have an AnimationPlayer node called "A" and have an animation named "main" inside in order to work in game!***

Using that animation node you do your scenery animation. Animation can be any length but it must be set to be looping in order to work correctly.
If you want to sync your animation to the music, you must manually align animation keys to song BPM. *(Length of single beat = 60 / BPM)*

***There's currently a bug in godot which breaks animation editor if snapping is larger than 1 second. So make sure that snapping is lower than 1 second to make everything working! This bug is already fixed in godot engine master and should arrive in near engine update.***

You can also make some bonus animations by creating second AnimationPlayer node called "A2" and it should have animation named "bonus" inside to make it playing when bonus occurs. If you want a bonus animation which would run only at 2, 3, or more combo, you would need more animations named "bonus2", "bonus3", and "bonus4" respectively.

Note that custom scenery overlays both video and static background.

### Exporting

In order to export your finished scenery to be used inside skin you need to do following steps:

1. Click "Project" tab and click "Export..." button

![scene1](https://github.com/user-attachments/assets/5ba12440-3728-4814-8f52-1c8fdca3fd21)

2. You'll get a window, where you need to find "Add..." button, click it, and select any platform (it doesn't matter which one you choose). If you don't have export templates installed, godot will throw at you a bunch of red errors, *just ignore all of them,* we only need "Export PCK/ZIP..." button to be working.

3. Click on "Resources" tab, turn on "Export selected scenes (and dependencies)" mode and then select scene which contains animation for your skin. If scene uses several other scenes you should check them as well.

4. Click "Export PCK/ZIP" button

![scene2](https://github.com/user-attachments/assets/144f079a-7583-4c92-a90b-79b2b4781c1a)

5. You'll open a "Save a File" window. Write anything into "File:" field, select file format, uncheck "Export with debug" and save whereever you want. You can select either ".pck" or ".zip" file format for export. Note that ".pck" files are harder to open externally without special tools.

![scene3](https://github.com/user-attachments/assets/8b724f0d-b2b6-4175-b144-dbc9a1710cc4)

6. Now you can insert this ".pck" or ".zip" file into skin editor and then you ***must write same path as in your scene project folder into "Scene Path" field*** to the scene which you wanna load as skin background. You can use "Ctrl+Shift+C" combination inside your project FileSystem window to copy right path, *but make sure to remove "res://" line at the start of the path!*

![scene4](https://github.com/user-attachments/assets/5d8be3d6-a36f-4166-85a0-37381377f78a)

7. Congratulations! You've added godot scenery as background!

### About scripting

While scripts are allowed to be included in scenes and do some cool stuff this way, on skin boot, game checks imported scene for having banned nodes and banned words inside all scripts. This is safety measure to ensure that no exploit or virus could be done this way.

*The list of banned nodes which aren't allowed in scene includes:*
"HTTPRequest","Window","AcceptDialog","ConfirmationDialog","Popup","PopupMenu","PopupPanel","FileDialog","MultiplayerSpawner","MultiplayerSynchronizer","ResourcePreloader"

*The list of banned words which aren't allowed in scene scripts includes:*
"FileAccess","DirAccess","IP","JavaClassWrapper","JavaScriptBridge","JavaScriptObject","JavaClass","GDExtensionManager","GDExtension","OS","ProjectSettings","ResourceLoader","ResourceSaver","Engine","bytes_to_var","bytes_to_var_with_objects","var_to_str","str_to_var","var_to_bytes","var_to_bytes_with_objects","dict_to_inst","inst_to_dict","JSONRPC","JSON","change_scene_to_file","change_scene_to_packed","get_multiplayer","MultiplayerAPI","MultiplayerAPIExtension","MultiplayerPeer","MultiplayerPeerExtension","MultiplayerSpawner","MultiplayerSynchronizer","ENetMultiplayerPeer","SceneMultiplayer","quit","reload_current_scene","unload_current_scene","Window","get_last_exclusive_window","get_viewport","get_window","propagate_call","propagate_notification","rpc","rpc_config","rpc_id","multiplayer","HTTPRequest","ResourcePreloader","FileDialog","HTTPClient","Crypto","DTLSServer","ENetConnection","PacketPeer","ENetPacketPeer","OfflineMultiplayerPeer","WebRTCMutliplayerPeer","WebSocketMultiplayerPeer","PacketPeerDTLS","PacketPeerUDP","WebRTCDataChannel","WebRTCDataChannelExtension","WebSocketPeer","PCKPacker","CryptoKey","PackedScene","SceneReplicationConfig","X509Certificate","ResourceFormatLoader","ResourceFormatSaver","StreamPeer","StreamPeerBuffer","StreamPeerExtension","StreamPeerGZIP","StreamPeerTCP","StreamPeerTLS","TCPServer","TLSOptions","UDPServer","UPNP","UPNPDevice","WebRTCPeerConnection","WebRTCPeerConnectionExtension","WebRTCDataChannel","WebRTCDataChannelExtension","XMLParser","ZIPPacker","ZIPReader","AcceptDialog","ConfirmationDialog","Popup","PopupMenu","PopupPanel"

## Tricks and tips

- You can reset any texture or button to standard value by right clicking it. However text fields can't be reset this way.
- If you wanna make bonus animation appear above "big arrow" animation, set z_index value of bonus animation objects to 900, or 1700 to overlay game field and UI
- It's a good practice to use multiple AnimationPlayer nodes, to control different object groups and their individual animations. You can play animations from those AnimationPlayer's in "main" animation by adding special animation tracks.
- Block animation FPS doesn't change = Reapply texture image to block, FPS setting works only for new textures.
- Game freezes when skin starts = It might be either scenery either video. Try removing each one by right clicking those options in skin editor.
If it's caused by scenery, it completely depends on what's in the scene and how it was exported. 
If it caused by video, make sure that video container is correct and try reencoding this video.
- No scenery appears even if pck file is assigned = Check does scene path is correct, it should be relative to your scene project path.
- Some particles and objects of custom scene background doesn't reset after game restarts = You must manually add toogle off and reset keys at the beginning of "main" animation for each object and particle.
- I use particles for bonus effects and they won't respond even if bonus occurs = Try enabling oneshot, and making life time 30-50% less than single music sample length.
