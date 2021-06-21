## Reference

![reference](https://i.imgur.com/iVc5OzA.png)   

1. upload button
2. pivot selector
3. input face selector
4. target position
5. target orientation
6. randomize multiple selector

## Introduction

An instance instruction will position a pre-fabricated asset unto one or several input faces. The asset will be loaded from an .obj file by using the upload button [(1)](#reference). Note that you might want to include a .mtl file detailing the asset's material information. For more info on this see [Instance Materials](#Instance-Materials).

Once the asset has been uploaded, the Instance instruction will position the asset's pivot [(2)](#reference) onto the target's face location [(4)](#reference). At the moment, the pivot is assumed to be at the origin (axis aligned) of the asset mesh and the location will be either the face's centroid or the center of it's bounding box. The asset will also be rotated to match an edge on the face [(6)](#reference) if specified. 

Lastly, the user may choose to keep or remove the target face by using [(3)](#reference).

## Transformation



It is possible to assign one of multiples labels to a single source. To achieve this simply specify the same source multiple times with different targets. By doing so for every input face or label tagged with a the source label, a random target label will be chosen. An example of this can be found [here](examples#random-rename).
