## Reference

![reference](https://i.imgur.com/EVmIKZ3.png)

1. The batch render button as described in [Batch Rendering](#batch-rendering)
2. The batch results button as described in [Batch Results](#batch-results)
3. The batch cancel button, a user may cancel any rendering job at any time.
4. The batch progress scrollbar showing visual progress of a batch job.
5. The batch progress scrollbar's hint showing numerical progress of a batch job. 

## Introduction

Batch rendering is the process by which variations of a threedee model are produced. The resulting models will be produced in standard fbx format and be available as soon as produced. See [Batch Results](#batch-results).

## Batch Rendering

Click on the play icon [(1)](#reference) on a project's tile in order to render multiple variations. Doing so opens the batch render dialog:

![batch_render](https://i.imgur.com/RCs4XDM.png)

The Batch Render Dialog is split in three main areas: Job [(1)](#batch-rendering), Geometry [(2)](#batch-rendering) and Performance [(3)](#batch-rendering). The job tab deals with the project-specific details while geometry and performance are mostly static configuration. 

To batch render a threedee model the user will first decide which variations of the model to use [(4)](#batch-rendering). For each of these variations a number of distinct models can be specified [(6)](#batch-rendering) or a number of space separated seeds [(7)](#batch-rendering). A seed is a serial number identifying a particular output. The user may also select which visual styles [(5)](#batch-rendering) to use in the rendering, these will determine the materials assigned.

Threedee can render in many different levels of detail and the user may decide which ones to obtain by using [(8)](#batch-rendering) and select the destination system with [(9)](#batch-rendering). You may save your current configuration for later use by clicking [(10)](#batch-rendering).

### Geometry

![batch rendering geometry](https://i.imgur.com/wiaVoUU.png)

The output geometry can be configured in terms of its triangulation (see [Triangulation](#Triangulation)), its default texture mapping method and orientation (see [Texture Mapping](#Texture-Mapping)).

### Performance 

![batch rendering performance](https://i.imgur.com/AqlDyRu.png)

Rendering performance can be controlled by how many physical threads are to be used [(1)](#performance), the more the quicker the rendering will get done. You must me cautious not setting this number too high or the computer's performance may downgrade. You may also use multithreading on a per-seed basis by selecting yes on [(2)](#performance).

## Batch Results

To access the results of a batch rendering operation click the folder icon [(2)](#reference) on a project's tile to open the results dialog:

![batch result dialog](https://i.imgur.com/N6Qav8E.png)

1. Open folder in the file system where the fbx files are generated.
2. Copy folder path to clipboard.
3. Show folder path.
4. Result toolbar: shows error and allow to copy seed information to the clipboard.

## Triangulation

By default, threedee produces n-gons as its output, most likely quads. This selector will allow for different triangulations. The options are:

* **no**: leave the results intact as n-gons.
* **all**: triangulate all faces.
* **concave**: triangulate only concave faces.

## Texture Mapping

Texture Mapping is a process where threedee is still underdeveloped, offering only a home-brewed mapping method called "unfold". To map specific materials and for general info see: [Texture Mapping](Texture-Mapping). In this case, any material without mapping will use the values provided. The orientation value is described in the texture mapping section.