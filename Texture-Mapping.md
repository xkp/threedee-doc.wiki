#Introduction

Texture mapping is the process of assigning planar coordinates to 3d geometry in order to accommodate textures. This is a vital process in creating realistic models. Threedee has been designed to support many methods of uv mapping, but currently only offers a [single method](#Unfold) of texture mapping. Our road map includes adding more mapping techniques.

Texture mapping is applied at the material level, as each material may decide its mapping technique or its orientation. Assigning mapping is done in the edit material dialog:

![material dialog](https://i.imgur.com/Rr6OD5Y.png)

1. Mapping method: only ["unfold"](#Unfold) is valid
2. Mapping orientation: How to orient the texture, it allows for any label or the special values "uv-horizontal" and "uv-vertical" that orient textures to the ground plane or the front plane, respectively.
3- Mapping scale: am additional scale that is multiplied to the original results.

## Unfold

The home brewed unfold mapping is designed for planar surfaces and aims at maintaining continuity and orientation. It "walks" connected faces propagating the previous uvs whenever possible. Assumes tiling textures and allows for scaling.