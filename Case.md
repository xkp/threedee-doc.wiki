## Reference

![reference](https://i.imgur.com/05d8mEA.png)   

1. add cases
2. case list

## Introduction

The case instruction classifies its input faces according to user-defined criteria. Cases are defined by expressions and are evaluated in order, these expression can use project's variables and bindings. Each case has a corresponding output that will reflect all input faces that match the case's expression.

#### Bindings

A binding is a local variable created per input, the value of that variable reflects an aspect of the input face that is chosen by the user. Bindings have a dedicated tab on the case instruction that looks like this:

![bindings](https://i.imgur.com/uTafVof.png) 

  

#### Extrude by Profile

All segments will be extruded by the specified profile. A minimal example [here](examples#extrude-by-profile).

#### Extrude by Amount

All profiles will be vertical, topping up at the specified amount. The height of the extrusion can be controlled by range or by variable. This is the simplest form of the instruction.

## Merging adjacent faces

When extruding multiple input faces, the merge option [(2)](#reference) controls whether the input faces will be extruded together or separately. Use merge = true only when you are expecting disjointed faces to collide with each other and thus creating a "merged" volume. Also, oftentimes its undesirable to extrude 2 segments that are opposite, this might create internal coplanar faces. For such scenarios, a merge option ([2](#reference)) is provided. By selecting "yes" to the merge operation only the perimeter of a group of faces will be extruded. 

This functionality is akin to the Merge instruction when merging faces. 

## Closed volumes

By default the faces that were just extruded are removed from the active mesh and this is the desired behavior for the large majority of cases. However, by using invisible faces it is possible to have a "floating" extrude. In such cases the closed volume option [(3)](#reference) can be set to yes in order to add a closing face to the volume.
