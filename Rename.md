## Reference

![reference](https://i.imgur.com/3w1ALlw.png)   

1. rename method
2. rename all faces 
3. rename all edges
4. rename specific labels

## Introduction

A rename instruction will return the same geometry in its input with new labels. The label selector in ([2](#reference)) will cause all faces to have the selected label. The label selector in ([3](#reference)) will do the same but for edges. 

There are two rename methods: manual and by condition. By default the manual method is used where the user will specify pairs of labels to be replaced
([4](#reference)). For finer control, the user may choose specific traits for segments to be replaced. For instance, you may replace only edges with a particular size or adjacency.

For more information, see our official lessons: https://www.youtube.com/watch?v=9IMz2vpsyS4&ab_channel=ThreedeeInc

## Randomizing 

It is possible to assign one of multiples labels to a single source. To achieve this simply specify the same source multiple times with different targets. By doing so for every input face or label tagged with a the source label, a random target label will be chosen. An example of this can be found [here](examples#random-rename).
