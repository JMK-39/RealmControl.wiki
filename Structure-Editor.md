**English** | [简体中文](结构编辑器)

# Structure editor

Use the in-game editor to capture a build as a draft, inspect it in 3D, and publish it as a structure that can generate in new terrain. The [structure generation guide](Structures) shows both the editor and a published courtyard generating in an Overworld.

## Capture a build

1. Run `/kt structure wand` to get the **Structure Controller** and mark corners A and B. The outline shows the result of your next click, including the Shift action. Add cut-out boxes to exclude parts of the selection.
2. Run `/kt structure`, choose **New from region**, and check the dimensions and tier before clicking **Scan**. Both commands require permission level 2. The selection must fit inside the world's build height.
3. Follow scan progress in the draft list. The scan reads the selection and uses normal Minecraft chunk loading when a chunk is unavailable. The time depends on the selection's height, content, and how much terrain must load. **Cancel scan** keeps the previous draft when canceling a rescan.
4. Select the draft to inspect the preview and open **Settings**, **Cut-outs**, **3D Edit**, or **Generation**. Double-click a container, spawner, or entity in the preview to open its properties. In **3D Edit**, Ctrl-click adds objects to the selection and double-click moves the camera to the target.

| Draft tier | Longest X or Z side | In-world check |
| --- | --- | --- |
| Small | Up to 64 blocks | **Test Place**, then **Undo Test** to restore the area |
| Medium | 65–256 blocks | **Test Place**, then **Undo Test** to restore the area |
| Mega | 257–4,096 blocks | Publish the draft and inspect it in new terrain |

## Publish a mega structure

RealmControl 26.11.26 extends the mega footprint limit to **4,096 × 4,096 blocks**. The limit applies to the horizontal footprint. Large previews use a coarser level of detail, while the published structure uses the captured blocks.

1. Open **Generation** and select eligible biomes. Set generation frequency, placement spacing, and the height mode. **Surface** follows terrain height with the selected embedding and offset. **Fixed height** uses the chosen Y coordinate for the bottom.
2. Choose spacing greater than **Separation**. The minimum separation for a mega structure is the longer horizontal side divided by 16, rounded up. A full-size 4,096-block side requires at least **256 chunks** of separation. The editor shows the required minimum, which keeps neighboring copies from overlapping.
3. Choose a foundation mode. **Fill below, clear above** fills gaps below the structure and clears terrain above it. **Fill below only** leaves terrain above it. Choose the foundation block and use cut-outs where you want natural terrain to remain.
4. Choose the **KineticCore data pack realmcontrol** publishing target and click **Publish**. Single-player worlds can use **Publish & Rejoin**. Restart a dedicated server after publishing so it loads the data pack. Update both mods together on the host and connecting clients. Use KineticCore 26.11.24 or newer on Forge 1.20.1 and 26.11.26 or newer on both NeoForge builds.
5. Explore new chunks in an eligible biome or use `/locate structure <structure_id>`. Minecraft places the structure as its chunks generate. Areas outside your loaded chunks can fill in later as you approach them. Existing chunks keep the terrain they already generated.

## Generation time in a test world

A 4,096 × 4,096 build can start appearing while most of its footprint is still unexplored. In one test on normal Overworld terrain, a player on NeoForge 1.21.1 flew 1,024 blocks at 32 blocks per second with a view distance of eight chunks. Across 655 server tick intervals, 95% lasted at most 51.3 ms. The longest lasted 1.01 seconds.

In a separate Forge 1.20.1 stress test, the generation queue processed all 65,792 chunks touched by the rotated build in **14 minutes 6 seconds**. After shutdown, every target chunk was present and fully generated. Both tests used 260 occupied 32 × 32 template tiles out of 16,384 possible positions. Dense builds, other mods, and concurrent server work can change the timings.

[World-generation settings and the video walkthrough](Structures) · [Installation and access](Installation)
