## Reference

![reference](https://i.imgur.com/eocJV7A.png)   

1. method selector
3. merge faces selector
4. closed volume selector
5. label assignment

## Introduction

The extrude instruction generates 3d volumes out of planar surfaces. It does so by "growing" a linear path (profile) per segment in the input face. The system will coordinate the extrusion for every segment and the collisions between them. 

It is important to notice that currently profiles must be y-monotonic, i.e. each segment distance to the origin must be larger or equal than the previous segment. This applies to negative profiles as well, which are perfectly legal as long as they don't contain overhangs.

For more information, see our official lessons: https://www.youtube.com/watch?v=c4bVUl6aVyk&ab_channel=ThreedeeInc

Extrude has three modes ([1](#reference)) that determine how to select the profiles for each segment:

#### Extrude by Manual Selection

Each segment will be extruded by the profile mapped to its label. This is the most common operation and therefore the default.

#### Extrude by Label

Each segment will be extruded by the profile specified by its label. Note that for each profile a label is created of the same name. A minimal example [here](examples#extrude-by-label). This is the most common operation and therefore the default.

#### Extrude by Fixed Profile

All segments will be extruded by the specified profile. A minimal example [here](examples#extrude-by-profile).

#### Extrude by Amount

All profiles will be vertical, topping up at the specified amount. The height of the extrusion can be controlled by range or by variable. This is the simplest form of the instruction.

## Merging adjacent faces

When extruding multiple input faces, the merge option [(2)](#reference) controls whether the input faces will be extruded together or separately. Use merge = true only when you are expecting disjointed faces to collide with each other and thus creating a "merged" volume. Also, oftentimes its undesirable to extrude 2 segments that are opposite, this might create internal coplanar faces. For such scenarios, a merge option ([2](#reference)) is provided. By selecting "yes" to the merge operation only the perimeter of a group of faces will be extruded. 

This functionality is akin to the Merge instruction when merging faces. 

## Closed volumes

By default the faces that were just extruded are removed from the active mesh and this is the desired behavior for the large majority of cases. However, by using invisible faces it is possible to have a "floating" extrude. In such cases the closed volume option [(3)](#reference) can be set to yes in order to add a closing face to the volume.
