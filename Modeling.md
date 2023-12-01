## Introduction

Functions are the central unit of processing in threedee. As in any procedural 3d modeler, the idea is to describe *how* a model is built instead of actually building the model out of vertices, edges and faces. A threedee function is a combination of assets and code whose job is to transform an input (often a plain drawing) into the desired 3d model.

For instance, the process of building a simple facade can be described as: start with a plot then raise the walls and finally build the roof. The interesting part is that once you teach the software how to build a house it then can build it for *any* plot at all. See the [tutorial](#tutorial) for an example of such a house.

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
* [Sidebar](Sidebar)
* [Instructions](Instructions)
* [Examples](Examples)

## Tutorial   

For this tutorial we will build a simple facade to illustrate threedee instructions. This example presents the user with the simple loop used anywhere in modeling: Cut/Select/Extrude. The combination of these three instructions will provide most of the static modeling in threedee. Download the tutorial from [here](files/Chimney.3de "Tutorial 1"): https://github.com/xkp/threedee-doc/wiki/files/Chimney.3de.

* [Input](#input)
* [Blueprint](#blueprint)
* [Elevation](#elevation)
* [Selection](#selection)
* [Extrusion](#extrusion)
* [Repeating the process](repeating-the-process)

### Input

1- Every new project in threedee starts with an input instruction. This provide the starting point for your model. Double click the input to edit the initial drawing and click the "compass" toolbar button (1) and then choose an appropriate size for your initial rectangle (2). Remember this is only a sketch, what is important here is that everything ought to be named. For convenience, we start with a compass, which assigns standard labels to the appropriate segments.

![drawing](https://i.imgur.com/xnqj2el.png)

2- After selecting your size (we're using 10x10 meters in this example), save by pressing CTRL+S or by pressing the save button in the toolbar

### Volume

1- Create a profile representing a facade. Note that we label all segments including those we will work on later (lower level and upper floors). Also note that we repeat the upper floor segments from 3 o 5 times.

![profile](https://i.imgur.com/lkD9Fib.png)

2- Create an extrude instruction by dragging the output connector and selecting "Extrude". On the properties window that appears automatically assign the newly created profile to the "south label"

![extrude](https://i.imgur.com/xoBybLr.png)

Congratulations, you have created your first volume! For whatever input your function receives the system will create a volume that contains a facade for each segment labeled south.

![results](https://i.imgur.com/EGimq1M.png)

2- Create a simple roof, on the cap face of the extrude we apply a simple inset and negative amount extrude;

![roof](https://i.imgur.com/oYEDDoE.png)

### Detail

1- Select the different faces we want to extend (labeled A and B in this case), once we have separated the faces we can do additional work on them.

![select](https://i.imgur.com/p9fk62O.png)

2- Apply cut instruction to facade: We cut a central area for the door and label the sides as "windows" to do further work.

![cut](https://i.imgur.com/EmejiPh.png)

3- From the cut, select doors and windows to further add processing, for windows, apply a repeat cut in order to create as many windows as can fit the space. 

![repeat](https://i.imgur.com/QwKANSF.png)

4- Apply a simple negative extrude to door and windows in order to create extra volume.

![negative extrude](https://i.imgur.com/tF5YgM7.png)

### Results

Your building should look like this:

![results2](https://i.imgur.com/mFrYvRh.png)

### Applying Functions and Materials 

Holes in the wall are not very visually appealing, so after we have the complete volume of our building we can add custom functions to our building. These functions are outside of the scope of the tutorial so we will only show the final result.

![cut](https://i.imgur.com/6iMcuOg.png)
