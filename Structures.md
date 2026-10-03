**English** | [简体中文](结构生成)

# Structures

The structure editor reads the active server registry and shows the generation parameters available for each structure.

- Disable an individual structure or change its weight within a structure set.
- Change generation frequency and salt.
- For random-spread placement, adjust spacing, separation, and linear/triangular spread type.
- For concentric-ring placement, adjust distance, spread, and count.
- Restore startup defaults captured from the server registry.
- Use the editor's locate/teleport tools to inspect enabled structures; cross-dimension structures may require changing dimension first.

Placement settings belong to a **shared StructureSet**. Editing or restoring them can affect sibling structures in the same set. Disabling one candidate does not automatically disable its siblings.

**Save All**, then reopen the world or restart the server to apply generation changes. They affect future chunks; they do not move, remove, or regenerate structures already present. Refreshing the registry list preserves unsaved local edits.
