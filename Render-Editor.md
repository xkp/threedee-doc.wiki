## Reference

![reference](https://i.imgur.com/IpEGZwj.png)   

1. Editor toolbar.
2. Another.
3. Shading options.
4. Miscellaneous toolbar.
5. 3D viewer.
6. Model info pane.
7. Selection pane.
8. Result pane.

## Introduction

The render editor is where modeling results are seen. It is recommended while modeling that results are consulted often as it makes it easier to correct mistakes. This editor consists on a large 3d viewer [5](#reference) showing the results of the current rendering or the previous one. A [toolbar](#render-toolbar) provides several and a [right pane](#right-pane) provides information and extra tools. Since rendering is a progressive operations, the results will be updated as they are calculated. 

The render editor is extremely useful tracking labels as controlled by the [view mode toolbar](#view-mode-toolbar). Selected faces will show not only their labels as its color but the labels of its edges as colored cylinders. Additional information for the current selection is updated on the [right pane](#right-pane).

The viewer controls are: 

* **Left-drag:** Rotate.
* **Mouse wheel:** Zoom.
* **Right drag:** Pan.

The following topics will be discussed in following sections:

* [Render Toolbar](#Render-Toolbar)
* [Right Pane](#Right-Pane)

## Render Toolbar

The render toolbar is split into: [editor toolbar](#editor-toolbar) [(1)](#reference), [variation toolbar](#variation-toolbar) [(2)](#reference), [view mode toolbar](#view-mode-toolbar) [(3)](#reference) and [miscellaneous toolbar](#miscellaneous-toolbar) [(4)](#reference).

### Editor Toolbar

This toolbar implements some common operations of threedee editor: close the editor and save the rendering state. Note that saving in the case applies to the variation being rendered. When a user uses the [another](#variation-toolbar) button thus generating a new variation he or she will have the option of keeping the original or choosing the current with the first two buttons. Subsequent renderings will remember the choice.

A third button ![save variation button](https://i.imgur.com/LyRiv0L.png) will keep the current seed and instead save the current rendering as a variation in the asset panel.

### Variation Toolbar

This toolbar contains a single button and it changes the current seed, triggering a new render. A seed is a number that, together with a polygonal input, identify a single variation. This is the coolest button in all the app.

### View Mode Toolbar

This toolbar controls the shading of the polygons displayed on the editor. It allows three modes:

* ![wireframe](https://i.imgur.com/wprKyek.png): Wireframe.
* ![label](https://i.imgur.com/srWqL5n.png) Labels: each face will show the color of the label applied to it.
* ![materials](https://i.imgur.com/RdB8H8V.png) Materials: each face will display the color of it's assigned material or a disturbing magenta if no material is assigned.

### Miscellaneous Toolbar

* ![screenshot](https://i.imgur.com/XuDsPyI.png): Screenshot: takes and stores a picture of the current render that will be used as your project's thumbnail.
* ![orbit](https://i.imgur.com/shoQuEp.png): Orbit: constantly rotates the model around the Y axis, good for contemplating one's skill.
* ![export](https://i.imgur.com/roQhgc2.png): Export: it downloads a development version of the model, the geometry in these models is largely repeated and possibly inconsistent, shouldn't be used in production.

## Right Pane

This pane [(6, 7, 8)](#reference) provides additional information about the rendering process and the user's selection. A info pane [(6)](#reference) will display stats once the rendering is finished. Note that this stats will differ from the production model. A selection pane [(7)](#reference) tracks the current selection, displaying labels and length when edges are selected. When faces are, it allos to chance either the material or the material class directly.

Lastly, a results pane [(8)](#reference) display a list of all executed instructions. For each instruction, an icon and a name are displayed along with a mini-toolbar ![instruction toolbar](https://i.imgur.com/9gYmacV.png) that displays potential errors, allows to hide/show the instruction's geometry and locates the instruction in the [Function Editor](Function-Editor), respectively. 

 




