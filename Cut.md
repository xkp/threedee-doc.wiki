## Introduction

A cut instruction will make consecutive partitions to a planar face. Each cut will be applied in order and by matching its source and target. So it is important the input faces and the cut itself is properly labeled. In addition to source and target segment constraints, each cut and the segments it produces can be further constrained in order to maintain the correctness of the results.

For more information check our official lessons: 
* Part 1: https://www.youtube.com/watch?v=z-Y3JKkaeJg&ab_channel=ThreedeeInc
* Part 2: https://www.youtube.com/watch?v=3Fap-odvwM0&ab_channel=ThreedeeInc

### Usage

Each cut starts with a drawing that sketches the input that is expected. Each segment in this drawing is called a "base" and a name is automatically assigned to it. This name, together with the name of the cuts and its resulting segments will be used to reference the segment when assigning *facts* (constraints) to it or any other segments. See the [Tutorial](examples#tutorial) for simple usage.

![reference](https://i.imgur.com/oyTgVMF.png)   

The naming convention is: The bases (1) are named base_#, the cuts (2) Cut_#_Cut, the resulting segments (3) Cut_#_(Source|Target)(L|R) and segments that are opposite to an already created one (4) will append "Opp" to the original segment name. Every cut creates 4 resulting segments and whether these segments are left, right, source or target depends on the direction the cut was made.

### Facts

We use the term fact instead of constraint because ours also include post-solution transformations that are only applied when a all constraints are met. The term means "should this instruction succeed, all listed facts will be true". We place facts on one or more segments and allow them a number of parameters. 

There are families of facts and we offer aliases for specific cases. For instance, a fact in the distance family contains a range [min, max]. For convenience we offer a "Exact Distance" fact that has only one parameter and corresponds to the case where min equals max. The following facts are available although not for each type of segment (base, cuts or cut results):

* **Angle facts:** ensures the angle between two segments is within a range. It's aliases are: parallel, perpendicular, exact angle.
* **Distance facts:** ensures the distance between two segments is within a range. It's aliases are: Exact Distance, Closer Than, Farther than.
    * Percentages: We allow ternary constraints where max or min are calculated based on a third segment. The provided distance percentage facts are: Distance %, Exact Distance %
* **Length facts:**: currently only available for cut results and bases, ensures the length of a segment is within a range. It's aliases: Exact Length, Shorter Than, Longer Than.
    * Percentages: We allow ternary constraints where max or min are calculated based on a third segment. The provided 
facts are: Length %, Exact Length %, Shorter Than %, Longer Than %.
* **Label facts:** ensures a particular segment will have a particular label. The provided 
facts are: Will Be Labeled, Opposite Will Be Labeled.

### Repeat Cuts

Often when dealing with arbitrary inputs, a modeler would like to fill spaces with as many cuts as possible. Imagine a space to be filled with windows, as the input grow in width more and more windows are needed. The cut instruction allows for terminal cuts (those whose left and right spaces contain no more cuts) to be repeat cuts.

Repeat cuts try to accommodate several spaces on any input. In particular, the input space is divided between the source and the target segments. We can distribute three types of repeat spaces: primary, secondary and margin. Each with potential moving ranges. The repeat operation has 2 modes:

### Repeat By Amount

When using this mode, the system will try to fit a fixed number of cuts regardless of the input size. It will still try to separate the primary spaces by a certain amount and any remaining space will be added to the beginning and end (margin) spaces. This is not of common use, but we've provided an example [here](examples#repeat-by-amount).

### Repeat By Length

When using this mode, the system will try to fit a variable number of cuts of variable lengths. The modeler will be in control of how the space is divided. The following dialog provides those options and n example can be found [here](examples#repeat-by-length). 

![repeat](https://i.imgur.com/GxabWpS.png)   

1. the repeat mode: by amount or by length
2. the primary distance and its range
3. the secondary primary distance and its range
4. a maximum number of cuts to be performed, optional
5. the size of the start and end segments if needed
6. how to distribute the leftover space: add to primary, secondary, or margin
7. how to orient every cut when source and target are not parallel
8. configure the labels for the created primitives
9. configure the labels for the edges created during the operation
