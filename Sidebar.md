## Reference

![reference](https://i.imgur.com/agmB8gE.png)   

1. Render button.
2. Tools Tab.
4. Label Tab.
3. Profile Tab.
5. Materials Tab.
6. Variation Tab.
6. Variables Tab.
7. Playback Tab.
9. Project Header.

# Introduction

The sidebar manages assets and the tools to edit them. It also contains the render button that creates 3d models from your current function. On top of the sidebar you can find the project panel ([9](#reference)) showing the current project's name and providing access to the project variables and options.

The asset tabs Labels ([9](#reference)), Profiles ([4](#reference)), Materials ([5](#reference)), Variations ([6](#reference)) and Variables ([7](#reference)) present a similar interface like this one: 

![assets](https://i.imgur.com/MYtzfU1.png)   

With a search bar, buttons to add and configure and a list of assets each with its own set of operations. You can double-click the sidebar icons to add an assets where applies.

The following tabs are available:

* [Tools](#tools)
* [Labels](#labels)
* [Profiles](#profiles)
* [Materials](#materials)
* [Variations](#variations)
* [Playback](#playback)

## Tools

The Tools Tab contains the appropriate editor for the current editor and its selection. In the reference the editor for the [Function Editor](Function-Editor) is shown and it contains the functions available to the user. Depending on the editor, this tab will change.

## Labels

Labels are a fundamental part in Threedee. For anything to work the system must know what is what, for instance, when ready to populate a façade, the system must know which faces are intended to be a façade. Therefore, faces and edges must be tagged with a correct label. 

Label assignment can happen in many ways depending on the instruction that produces the geometry. For instance, when extruding profiles, each profile segment can be assigned a label so every face produced by that segment carries such label. On drawing editors the "assign" action is used to tag the current selection with the corresponding label.

In many cases, the system would automatically assign predefined labels to edges, such labels are: north south east and west. There is nothing special about these labels, they are simply provided to avoid repetition and to communicate among functions. 

### actions

* **edit**: it will open a dialog allowing the user to edit or create labels.
* **hide**: it hill hide the asset.
* **assign**: it will assign the label to the selection on the current editor.

## Variations

Each threedee model is unique, controlled by an initial drawing (called sketch, or function input) and a *seed*, which is a number controlling the generation of random numbers for a particular variation. A consequence of this is that a variation you might like while rendering may be lost. In the rendering window, seed variations can be saved as the "default" or be create as a new variation in the asset tree.

Some other variations can be produced with new sketches, where a more nuanced drawing can be specified and then used in the batch render dialog. 

### actions

* **edit**: it will open a drawing editor where the variation sketch can be edited.
* **hide**: it hill hide the asset.
* **render**: it will render the variation.

## Profiles

Profiles are used as part of the extrude instruction and create volume from flat faces. Profiles are open curves describing a path that segments follow to form volumes. Each profile segment will create a quad in 3d space that will be tag with a particular label. The use also may define the labels for each of the 4 edges on that quad, by default those edges are labeled with the default labels NSEW.

Profile segments can be controlled using variables, for instance, the height of all segments marked as "first floor" can equal the value a variable. In such case, not only several profiles can be guaranteed to end at the same point, but that point can be changed changed by the end user without having modify the profile.

The direction of the profile in the editor determines the shape of the extrusion. Profiles going to the right will produce geometry moving "out" of the original segment. In other words, the geometry would grow wider. Profiles moving to the left will shrink the extrusion often to the point of collapsing it. Imagine a simple house roof. Conversely, profiles going "up" in the y axis will create positive volume and negative profiles will move inwards, such as in a swimming pool.

Overhangs, defined as profiles which segments move both up and down are not yet supported.

### actions

* **edit**: it will open the profile editor.
* **hide**: it hill hide the asset.
* **assign**: it will assign the profile to the selection on the current editor.

## Materials

Materials provide color information on geometric primitives. A reference can be found in [Materials](Materials). Material packs can be imported from other projects as asset packs. As discussed in the reference, material assets include styles, which are named collections of materials intended to control the material set randomly applied to a rendering without modifying the function that created said rendering.
 
### actions

* **edit**: it will change whole editor to edit the selected function, will not be visible for imported functions.
* **hide**: it hill hide the asset.
* **delete**: it will remove the function from your project. This operation applied only to styles and can not be undone.

### Playback

As projects get complex we provide tools for the user to review the last run. When activated, playback will display the connectors that were executed during last run in a different color while showing the list of values that the variables took.

## Configuration Dialog

The configuration dialog is used to manage all the assets (as opposed to only the visible ones in the asset tree). As depicted below as (1), all of the assets are accessible through the dialog. Make sure to click (2) for assets not fitting the tab control.

All tabs present a list of assets each with a list of actions (3). Such actions include show/hide, clone and in certain cases remove. Marked as (4) is the name of the asset, which can be edited to rename the asset.

***

![reference](https://i.imgur.com/kTMiU7y.png)   

## Options Dialog

Basic rendering configuration:

![options dialog](https://i.imgur.com/MP9SE2m.png)   

1. Whether or not use multiple threads to perform calculations. Speeds up rendering considerably.
2. Selects the level of detail to render in.
3. Shows and edits the seed for the current render. 