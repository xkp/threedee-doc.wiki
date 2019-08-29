## Reference

![reference](https://i.imgur.com/UAGKXS8.png)   

1. model selector
2. merge faces selector
3. label assignment

## Introduction

The extrude instruction generates 3d volumes out of planar surfaces. It does so by "growing" a linear path (profile) per segment in the input face. The system will coordinate the extrusion for every segment and the collisions between them. Extrude has three modes ([1](#reference)) that determine how to select the profiles for each segment:

* label profile: get the profiles from the segment's label. If no segment has a profile assigned an error is thrown.
* amount: all profiles will be vertical, topping up at the specified amount.
* fixed profile: extrude every segment with the provided profile.

It is important to notice that currently profiles must be y-monotonic, i.e. each segment distance to the origin must be larger or equal than the previous segment. This applies to negative profiles as well, which are perfectly legal as long as they don't contain overhangs.

## Merging adjacent faces

Oftentimes its undesirable to extrude 2 segments that are opposite, this might create internal coplanar faces. For such scenarios, a merge option ([2](#reference)) is provided. By selecting "yes" to the merge operation only the perimeter of a group of faces will be extruded. 

