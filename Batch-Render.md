## Reference

![reference](https://i.imgur.com/zIqhyew.png)

1. Tabs: Job, Geometry, performance.
2. Choose the variations to render.
3. Choose Style.
4. Determine how many models to render per variation.
5. Choose level of detail.
6. Choose output type.

## Introduction

Batch rendering is the process by which variations of a Threedee model are produced. The user will be able to generate an unlimited amount of models in several levels of detail [(5)](#reference) and output formats [(6)](#reference). You can select many LODs and formats at the same time. You can also render specific seeds per variation.

## Batch Rendering

From the project management screen click on the batch icon, doing so opens the batch render dialog in the reference.

The Batch Render Dialog is split in three main areas [(1)](#reference): Job , Geometry and Performance. The job tab deals with the project-specific details while geometry and performance are mostly static configuration. 

To batch render a Threedee model the user will first decide which variations of the model to use [(2)](#reference). For each of these variations a number of distinct models can be specified [(3)](#reference) or a number of space separated seeds [(4)](#reference). A seed is a serial number identifying a particular output. The user may also select which visual styles [(3)](#reference) to use in the rendering, these will determine the materials assigned.

Threedee can render in many different levels of detail and the user may decide which ones to obtain by using [(5)](#reference) and select the destination system with [(6)](#reference). You may save your current configuration for later use by clicking [(7)](#reference).

### Geometry

![batch rendering geometry](https://i.imgur.com/B5SOyNL.png)
1. Triangulation 
2. Export units
3. Texture Mapping

#### Triangulation
By default, Threedee produces n-gons as its output, most likely quads. This selector will allow for different triangulations. The options are:

* **no**: leave the results intact as n-gons.
* **all**: triangulate all faces.
* **concave**: triangulate only concave faces.

#### Texture Mapping

Texture Mapping is expected to change significantly, offering only a home-brewed mapping method called "unfold". To map specific materials and for general info see: [Texture Mapping](Texture-Mapping). In this case, any material without mapping will use the values provided. The orientation value is described in the texture mapping section.

### Performance 

![performance](https://i.imgur.com/hal1xa4.png)

Rendering performance can be controlled by how many physical threads are to be used [(2)](#performance), the more the quicker the rendering will get done. You must me cautious not setting this number too high or the computer's performance may downgrade. You may also use multithreading on a per-seed basis by selecting yes on [(1)](#performance).
