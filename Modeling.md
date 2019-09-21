## Introduction

Functions are the central unit of processing in threedee. As in any procedural 3d modeler, the idea is to describe *how* a model is built instead of actually building the model out of vertices, edges and faces. A threedee function is a combination of assets and code whose job is to transform an input (often a plain drawing) into the desired 3d model.

For instance, the process of building a simple house can be described as: start with a plot, make some cuts to it to define the living spaces (yard, main house, chimney, backyard), then raise the walls and finally build the roof. The interesting part is that once you teach the software how to build a house it then can build it for *any* plot at all. See the [tutorial](#tutorial) for an example of such a house.

Each step (or instruction) builds on the results of the previous one. In threedee, we represent instructions as visual nodes (see [Function Editor](Function-Editor)) each with inputs and outputs. Those are connected to each other forming the instruction graph whose execution builds procedural 3d models. At the root of such graph is an special instruction "input" which receives the initial geometry (the plot in the house example) and from there on, any instructions whose input is fulfilled gets executed.

Then there is the issue of correctness. A house is not good when the main door looks at the backyard.  And since we can work with any arbitrary input, we must enforce rules to ensure that the final product makes sense. We call our technique "constrained sketches", where the word sketches is used to signify that whatever the user draws is just an idea of the actual geometry that will be processed. Therefore the user must specify the conditions for any input to be suitable for a particular function. A house can not be built on a plot that is just a few centimeters in size.

Finally, the objective of a procedural modeler is to be able to generate different variations of a single structure. We must produce models that are not only correct, but unique and visually distinct. threedee offers a wide array of randomization:

* input variations: such as the plot in the house, a threedee model will be built on arbitrary surfaces.
* measurement variations: most our instructions allow a range of measurements and each individual variation will be built using a random value on the range.
* interpolation variations: for drawings, the system allow to specify a second drawing and have it automatically choose a variation in between the 2 drawings as the result.
* structural variations: the may choose among different structural options, for instance, different doors to fill a space or several garden designs.
* material variations: we've build an style system so each rendering may have a distinct, yet coherent, set of materials.

In the rest of this page we will present a [step by step tutorial](#tutorial), but for more in-depth information you can check this links:

* [Function Editor](Function-Editor)
* [Asset Panel](Asset-Panel)
* [Instructions](Instructions)
* [Examples](Examples)

## Tutorial   

For this tutorial we will build the house with chimney used to illustrate threedee on the introduction page. This example presents the user with the simple loop used anywhere in modeling: Cut/Select/Extrude. The combination of these three instructions will provide most of the static modeling in threedee. Download the tutorial from [here](files/Chimney.3de "Tutorial 1"): https://github.com/xkp/threedee-doc/wiki/files/Chimney.3de.

* [Input](#input)
* [Blueprint](#blueprint)
* [Elevation](#elevation)
* [Selection](#selection)
* [Extrusion](#extrusion)
* [Repeating the process](repeating-the-process)

### Input

1- Every new project in threedee starts with an input instruction. This provide the starting point for your model. 

![input](https://i.imgur.com/OpAEYe0.png)

2- Double click the input to edit the initial drawing and click the "compass" toolbar button (1) and then choose an appropriate size for your initial rectangle (2). Remember this is only a sketch, what is important here is that everything ought to be named. For convenience, we start with a compass, which assigns standard labels to the appropriate segments.

![drawing](https://i.imgur.com/bBwyj67.png)

3- Save by pressing CTRL+S or by pressing the save button in the toolbar

### Blueprint

1- We will separate spaces by applying a Cut operation. Cuts perform successive partitions of planar spaces.

![cut](https://i.imgur.com/scFdAMl.png)

2- Double click the newly created instruction to edit. And start with a similar compass, you will notice you can not change the drawing anymore. No worries, this is just a sketch. Drag a line from anywhere left of the side segment marked as west (dark green) to the right of the east segment. 

![cut](https://i.imgur.com/f7CNaHx.png)

Congratulations, you have created your first cut! For whatever input your function receives the system will perform that cut from west to east. But this will hardly be enough to support arbitrary inputs, as you can see on the right, we have added facts (constraints) into the cut. So no matter the input, the cut 0 will be parallel to the south side and keep a suitable distance, that also may change.

3- Repeat the process until all the spaces you want are present in the drawing. Then tag the areas by creating the appropriate labels: lawn, backyard, house and chimney. The end result would look like this:

![cut](https://i.imgur.com/6iMcuOg.png)

### Elevation

1- Now that we have a 2d blueprint of the house we to turn it 3d. This is accomplished by creating the appropriate profiles and assigning them to specific segments in the cut. You will create 3 profiles: front (1), back (2) and chimney (3) that look like this:

![profiles](https://i.imgur.com/xWaOhrj.png)

2- Still on the cut editor (and the bullets refer to its drawing), assign the profiles to the appropriate segments as follows: assign the front profile to segment (1), back to (3) and chimney to (3) and (4).

## Selection

Once we have a correct blueprint, it is often the case we would like to apply different transformations to different spaces. We might want to build a fence for the backyard and so on. The select instruction is used to filter labeled faces so the user can apply the appropriate transformations:

1- Create a Select instruction and add the labels we are concerned with:

![select](https://i.imgur.com/9QFXZo5.png)

2- make sure your model now looks like this

![select](https://i.imgur.com/cxJlB9W.png)

## Extrusion

Even though we have assigned elevation to our faces, the model is still 2d. We must perform extrusions for both the house and the chimney. These instructions will not need further configuration since the elevation is already baked into its input.

1- Connect extrusion instructions to both the chimney and house so your model now looks like:

![extrude](https://i.imgur.com/KjlazBt.png)

2- Render!

![extrude](https://i.imgur.com/Jj66d8o.png)

## Repeating the process

So far we've seen the fir iteration of the cut-select-extrude cycle. And so far we've produced a coarse mesh of the house we intend to build. To continue adding detail you need to continue executing CSE cycles on the resulting faces until you achieve the required level of detail.

Naturally it is not always necessary to execute the full cycle, in our closing example we will add a hole in the chimney. In this case a select is not needed since we can directly obtain the the top face of the chimney extrude (its *cap* face) and we will forgo the cut since we only need to inset the face. No profiles are needed, either, since we will apply an straight extrude with a negative amount:

![detail](https://i.imgur.com/YvTU3Oy.png)
![detail](https://i.imgur.com/aDMxj6m.png)

