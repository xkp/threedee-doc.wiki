## Reference

![reference](https://i.imgur.com/bkpmiIb.png)   

1. upload button
2. pivot selector
3. input face selector
4. target position
5. target orientation
6. randomize multiple selector

## Introduction

An instance instruction will position a pre-fabricated asset unto one or several input faces. The asset will be loaded from an .obj file by using the upload button [(1)](#reference). Note that you might want to include a .mtl file detailing the asset's material information. For more info on this see [Instance Materials](#Instance-Materials).

Once the asset has been uploaded, the Instance instruction will position the asset's pivot [(2)](#reference) onto the target's face location [(4)](#reference). At the moment, the pivot is assumed to be at the origin (axis aligned) of the asset mesh and the location will be either the face's centroid or the center of it's bounding box. The asset will also be rotated to match an edge on the face [(6)](#reference) if specified. 

Lastly, the user may choose to keep or remove the target face by using [(3)](#reference). A minimal example can be found [here](examples#basic-instance).

For more information, see our official lessons: https://www.youtube.com/watch?v=EYkVfB15oqI&ab_channel=ThreedeeInc

## Transformation

Once the instance is positioned on top of the target face, additional transformations are possible. The position, rotation and scale are configurable using the Transform tab pictured below. 

![transform](https://i.imgur.com/HTbrKeQ.png)   

## Instance Materials

Materials can be uploaded along with the .obj file. These materials will be passed verbatim into the output unless they match style classes. When a class is specified as material name, the regular mapping process will occur and the output will contain the style's materials.