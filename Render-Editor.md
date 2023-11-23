## Reference

![reference](https://i.imgur.com/utScWNd.png)   

1. Another variation.
2. Shading options.
3. Download model.
4. Result panel.
5. Model info pane.

## Introduction

The render editor is where modeling results are seen. It is recommended while modeling that results are consulted often as it makes it easier to correct mistakes. This editor consists on a large 3d viewer showing the results of the current rendering or the previous one. A [toolbar](#render-toolbar) provides several tools and a [tool window](#Render-Tools) provides information and extra tools. Since rendering is a progressive operations, the results will be updated as they are calculated. 

The render toolbar provides several functionalities. It would allow the user to render different variations using ([1](#reference)), download the current object in .obj format ([3](#reference)) and change the view type ([2](#reference)). 

The render editor is extremely useful tracking labels as controlled by the [view mode toolbar](#view-mode-toolbar). Selected faces will show not only their labels as its color but the labels of its edges as colored cylinders. Additional information for the current selection is shown on the footer. 

The viewer controls are: 

* **Left-drag:** Rotate.
* **Mouse wheel:** Zoom.
* **Right drag:** Pan.

The following topics will be discussed in following sections:

* [Render Toolbar](#Render-Toolbar)
* [Render Tools](#Render-Tools)

## Render Toolbar

![toolbar reference](https://i.imgur.com/qrlZQYR.png)   
1. Renders a different variation of the current model.
2. Create a new variation asset with the current configuration.
3. Change the shading: in order: wireframe, labels, materials and preview. 
4. Misc: show/hide grid and rotate model. 
5. Project's image: either use the current render or import a new image. 
6. Download current model. 
7. Close the editor, by clicking save the current variation (seed) changes to the one currently rendered. 

## Render Tools

The sidebar tools [(4)](#reference) provides additional information about the rendering process and the user's selection. A info pane [(5)](#reference) will display stats once the rendering is finished. Note that this stats will differ from the production model. The result list displays all executed instructions. For each instruction, an icon and a name are displayed along with a mini-toolbar that displays potential errors, allows to hide/show the instruction's geometry and locates the instruction in the [Function Editor](Function-Editor), respectively. 

It is very useful to be able to click any particular geometry and then navigate to the instruction that created said geometry. 

 




