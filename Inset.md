## Reference

![reference](https://i.imgur.com/9yvwser.png)   

1. how much to inset
2. range 
3. merge input selector
4. label tab

## Introduction

The inset instruction will take a planar surface and create a new geometry at which center is a scaled version of the original face (referred as result) and a quad for each segment filling up the remaining space (sides). Another way to look at it is: each segment is pushed inwards to create the result. The amount of the inset is a random positive number between value ([1](#reference)) and range ([2](#reference)).

Insets are especially useful when dealing with complex geometry. An example can be found [here](examples#basic-inset).

For more information, see our official lessons: https://www.youtube.com/watch?v=N48LeW2us44&ab_channel=ThreedeeInc

## Merging adjacent faces 

When an inset receives multiple adjacent inputs, the merge option (3) allows the user to forgo internal edges and only apply the inset operation to the perimeter of the input.
 