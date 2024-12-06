# Level Editor Manual
***BEWARE:*** *This manual is still under construction. Some parts may still be incomplete or outdated.*

[← Back to wiki home](../)
### Table of Contents:
- [1. Fundamentals](#1-fundamentals)
- [2. Tools](#2-tools)
  - [2.1. Tool: Create](#21-tool-create)
  - [2.2. Tool: Erase](#22-tool-erase)
  - [2.3. Tool: Recolor](#23-tool-recolor)
  - [2.4. Tool: Rotate](#24-tool-rotate)
  - [2.5. Tool: Select](#25-tool-select)
- [3. Models](#3-models)
- [4. Save Dialog](#4-save-dialog)
- [5. Level Publish & Workshop Upload](#5-level-publish--workshop-upload)
- [6. Steam Cloud](#6-steam-cloud)


### 1. Fundamentals
The level editor was designed to be used with a screen resolution with an aspect ratio of 16:9 and at least 1920x1080. You may experience issues if your resolution doesn't match these parameters.

In Wobbler, the Y axis is the vertical one, while X & Z are the horizontal ones. The game is made in Unity.

The primary way to use the level editor is to interact with the 2D top-down isometric view. You can move around a grid-locked position with WASD, and up/down with scroll wheel.

In this 2D view, the X axis is from left -> right, the Z axis is from bottom -> top, and Y axis is from "in front of you" (below you) -> "behind you" (above you). Level nodes will have labels on them with their name (or "multiple" if many), and a numeric label if it's above or below your position.

When you scroll up and down, you change height levels of where you're positioned and where you're placing/targeting with tools. Or in other words, you change your position on the Y axis. We'll sometimes refer to these as "height layers" or "layers" for short.

There's also a 3D camera preview you can use and move around in, however this is only a preview and you can't interact with it aside from moving. Note that moving in this 3D preview will also move you in the 2D isometric view.

You can select tools by using the keys 1-5, or clicking their icon. Each tool has its own properties to change how it works, to the right of the tool selection menu.

Near the top right of the screen, to the right of the tool properties, there are global options you can change, and actions such as moving your position or going back to the start.

Completely to the top right, there are buttons for the following actions: Save, Load, Reset, Exit (Back to menu).

You can playtest your level by pressing the "Play" button at the bottom right. You can only play a level if it has a start and end node, and it's been saved.

At the bottom of the screen, there are a few values shown that may be useful, such as your position and mouse position.

You can use CTRL+Z & CTRL+Y to Undo or Redo actions which add or remove nodes. This occasionally has some odd issues if abused, but with most normal usage it works fine. If you try to break it, you will, and you will likely crash the game. If you're using undo/redo a ton, you should probably save your level regularly.

### 2. Tools
As mentioned in the fundamentals, you can select tools by using the keys 1-5, or clicking their icon in the top left of the level editor window. Each tool has its own properties to change how it works, to the right of the tool selection menu.

### 2.1. Tool: Create
This is the tool you can use to create new level nodes - this is likely the tool you'll be using the most.

You can select the model you're creating with this tool at the bottom of the screen. More details on the models can be found in the [Models section](#models). The color can be set from the bottom left - you can click the big button to get a color picker, right click it to set favorite colors, and click the smaller icons to pick from your favorite or recent colors.

The first three properties are relatively straightforward: scale, rotation, and position offset vectors. The scale controls the size of your new node, the rotation controls its rotation, and position offset moves the node by the given vector, away from its initial grid position. These numbers can almost be whatever you want, but scale cannot be 0 or above 1000 (though you can also scale the entire level).

You can press R to add 45 to the Y rotation, or shift+R to substract 45 from the Y rotation.

The next set of properties, the alignment controls, are a bit trickier to understand, but they are crucial to building more complex levels efficiently. Essentially, these change how your model is aligned to its grid position, for when your model is not exactly 1x1x1. There is a preview of how this will affect your model placement alongside the alignment controls.  
For example, if you have a cube pillar with a scale of x=1,y=8,z=1, and you want to place it on the ground, having the alignment on Y- will allow you to place it on the ground while your position is on the same level as the ground. If you had centered alignment settings, it would be going 4 into the ground and 4 above the ground. Similarly, if you want to place something on a wall, or combine multiple planes, it may be useful to use the X/Z alignment options - try it out for yourself.

It's possible to ignore the alignment controls and align things manually, but they make it a lot easier when used properly.

You can use the 3D camera preview to focus on your mouse position to preview what you're placing. Don't forget to move up/down by scrolling if needed.

### 2.2. Tool: Erase
This tool is relatively straightforward - it deletes targeted nodes.

There is one property to change which nodes it targets on the targeted mouse position:

*   Layer (first): Targets the first model on the current height layer
*   Layer (all): Targets all models on the current height layer
*   All (first): Targets the first model on all height layers
*   All (all): Targets all models on all height layers

**NOTE:** nodes on your target mouse position will only be targeted if their root grid position is the same as your mouse position, i.e that node's label is where you mouse is. In other words, if you have a 10x10 floor plane, you can't erase it from just any mouse position where it's seen, but only the one where you placed it, and you may also have to be on the same height level depending on your above targeting selection. This applies to all forms of node targeting in the level editor, including the Select tool.

You can also use the [Select tool](#25-tool-select) to delete nodes, this could be more convenient if you have multiple overlapping nodes.

### 2.3. Tool: Recolor
This tool recolors targeted nodes using your currently selected color.

This tool uses the same node targeting scheme as the [Erase tool](#22-tool-erase).

### 2.4. Tool: Rotate
This tool rotates targeted nodes using the supplied vector.

This tool uses the same node targeting scheme as the [Erase tool](#22-tool-erase).

### 2.5. Tool: Select
This tool allows you to select a rectangular area of nodes to modify their properties, move them, copy/paste them and access advanced behaviors. If you plan to use advanced behaviors, you'll also be using this tool a lot.

To select an area, simply click and drag over the area you want to select. You can also scroll up/down before you release left click to select multiple height layers.

Once you've selected an area with nodes inside of it, you should see a new window pop up, with a dropdown of all the selected nodes. From this menu, you can see and modify all the node's modifiable properties, or delete the node.

This is where you can set or modify more advanced behaviors, such as speedboost values (speed increase, set minimum speed, and set maximum speed), teleporting to target node IDs, hiding/showing other nodes, etc. You can see nodeIDs from this menu, and from the dropdowns within this menu. If you need to find the nodeID of a node, select it.

You can also move or recolor your selection by using the action buttons within the selection tool properties.

You can also copy/paste your entire selection. Unfortunately, there's no way to rotate before pasting. You can choose to paste literally, or relatively. This won't matter for most usages, but it could be useful for some complex behaviors.

If pasting literally, any references to nodeIDs (e.g from a trigger hiding or showing another node) will be kept as-is, continuing to target the originally copied node. If pasting relatively, any references to nodeIDs where the target nodeID is included in the clipboard will be referencing the newly pasted node matching the original one, rather than the originally copied one. If the target nodeID wasn't in the clipboard, it will continue to target the originally defined nodeID.

### 3. Models
Models are seperated by category: Function, Normal, and Smoothed.

- ***Function*** models either provide critical race-related functions (Start, Finish, Checkpoints), or access to advanced behaviors (Triggers, Speedboosts, Lights). Note that checkpoints also act as triggers, so you can access advanced behaviors from those as well.
- ***Normal*** models are standard minimal building blocks to build your level.
- ***Smoothed*** models are similar to normal models, building blocks to build your level, but smoother and some including curves.

The vast majority of models are, by default, contained within a perfect 1x1x1 area, just like the cube. There are however a few exceptions to this: Planes, Walls, and Triangles. These nodes are, by default, placed just outside of their grid position, by a 0.01 offset. For planes & triangles, they are just under the grid position, for walls, they are just outside the grid position from the side. These nodes also have a 0.01 width by default. This means that a plane or triangle will perfectly align with a cube that's 1 height layer under it, and a wall will perfectly align with a cube that's 1 grid position beside it.

### 4. Save Dialog
If you want to change your creator name, you must either change your Steam name, or change your name from the settings and enable "Always use below Non-Steam Name".

**Validation limits:**
- Creator name: 32 characters max
- Level name: 64 characters max
- Description: 1024 characters max (you will be able to edit the actual description on steam afterwards)

**Thumbnail generation:**
- There are options to round your position or aim angle so that you can get a precise shot if you'd like.
- Similarly to the 3D preview in the level editor, you can move and aim around in this view, as well as scroll to zoom out or zoom in.
- Once ready, simply save the thumbnail and it will be saved in the `SerializedBinaryData/levels/thumbs` folder. Thumbnails aren't versioned like the levels are, so this folder shouldn't get filled up much.

### 5. Level Publish & Workshop Upload
There's four small steps you must do before uploading your level to the workshop.

1. Beat your level at least once (get the best PB you can)
2. "*Publish*" your level. To do this, you must load the level from the level editor, and then either beat it or open the pause menu and press "Publishing Actions" to find the "Publish level" button.

    This does not upload it to the workshop, all it does is associate your PB replay with the level. Note that this also "copies" your level into the `published` folder. You'll have to load this version of the level in order to upload it to the workshop. You should also be able to do it right after publishing, but be careful not to load from the unpublished version after it's been published.
3. Now that your level is published, you can upload it to the steam workshop via the in-game UI. Before this though, make sure you have agreed to the [Steam Workshop Legal Agreement](http://steamcommunity.com/sharedfiles/workshoplegalagreement). **You actually have to open this link and click a checkbox while signed into your Steam account, or your level will remain private.**
4. Now for the actual upload. Find the "Upload Level to Steam Workshop" button the same way you found the "Publish Level" button. From there, it's basically a 1-click process. There will be some oddly timed loading screens, let them cook, and it should be done within a minute or so at most, usually less. The URL to your new workshop level should be opened once the process is complete.

**How to customize your thumbnail before the upload:**

As mentioned above, generated thumbnails are saved into the `SerializedBinaryData/levels/thumbs` folder. Find your level thumbnail in there, open it up in your favorite image editor, and go crazy before uploading it (keep it PG-13 and within limitations of the Workshop Agreement of course). The thumbnail must be saved as .jpg with the exact same filename it was generated with, and it has to stay in the same folder.

### 6. Steam Cloud
Basically everything that's important gets backed up to Steam Cloud, as long as you leave them in their default paths. I encourage you to also occasionally back some things up yourself if they mean a lot to you.

Note: The `SerializedBinaryData` folder can be found at some variation of `[Steam Install]/SteamApps/common/Wobbler/Wobbler_Data/SerializedBinaryData` depending on your OS.

- All `.bin` files in the `SerializedBinaryData` folder. This includes your settings, stats/achievements, and any copies of those files.
- All `.lvlbin` files in the `SerializedBinaryData/levels` folder, and any subfolders inside (recursively).
- All `.replaybin` files in the `SerializedBinaryData/replays` folder, and any subfolders inside (recursively).
- All `.jpg` files in the `SerializedBinaryData/levels/thumbs` folder.

See for yourself how this is configured in the Steamworks backend (Steam Auto-Cloud configuration):
![Steam Auto-Cloud configuration](https://blueguyentertainment.com/content/images/WobblerSteamAutoCloudConfiguration.png)