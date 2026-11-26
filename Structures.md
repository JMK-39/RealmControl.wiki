**English** | [简体中文](结构生成)

# Structures

The structure-generation page reads the active server registry and shows the generation parameters available for each structure.

**Back** sits at the top left of both the structure list and individual rule editor. Rule lists and editing fields keep their existing positions; long header titles scroll in the space beside the controls.

- Disable an individual structure or change its weight within a structure set.
- Change generation frequency and salt.
- For random-spread placement, adjust spacing, separation, and linear/triangular spread type.
- For concentric-ring placement, adjust distance, spread, and count.
- Restore startup defaults captured from the server registry.
- Use the editor's locate/teleport tools to inspect enabled structures; cross-dimension structures may require changing dimension first.

Placement settings belong to a **shared StructureSet**. Editing or restoring them can affect sibling structures in the same set. Disabling one candidate does not automatically disable its siblings.

**Save All**, then reopen the world or restart the server to apply generation changes. They affect future chunks; they do not move, remove, or regenerate structures already present. Refreshing the registry list preserves unsaved local edits.

## Preview and edit a draft

**In-game demo**

Mark your build with the Structure Controller, then open its draft with `/kt structure`. Double-click an entity in the 3D preview to open its inspector. Use **Test Place** to check the draft in the world before publishing.

![Captured steps for marking a build, opening its 3D draft, and inspecting an entity](https://raw.githubusercontent.com/wiki/JMK-39/RealmControl/media/showcase-20261126/en/realm-structure-editor.gif)

Use `/kt structure wand` to get the **Structure Controller** and mark the A and B corners of a build. Open the editor with `/kt structure`. Both commands require permission level 2. The outline previews the next click in the active mode, including the target selected with **Shift**. Cut-out boxes have separate outlines. The panel shows the current mode, dimensions, tier, and cut-out count.

Choose **New from region** in the structure editor to review the selection and scan it into a draft. The draft list shows each draft's thumbnail, tier, and status. The selected draft shows a preview and controls for **Settings**, **Cut-outs**, **3D Edit**, and **Generation**.

Double-click a container, spawner, or entity in the preview to open **3D Edit** with that object selected. Use the inspector to edit it. In **3D Edit**, Ctrl-click adds objects to the selection, and double-click moves the camera to the object. Saved changes update the draft thumbnail when you return to it, including in other worlds that share the draft.
