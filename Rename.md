## Reference

![reference](https://i.imgur.com/LcYcQWv.png)   

1. rename all faces 
2. rename all edges
3. rename specific labels

## Introduction

A rename instruction will return the same geometry in its input with new labels. The label selector in ([1](#reference)) will cause all faces to have the selected label. The label selector in ([2](#reference)) will do the same but for edges. If finer control is needed, any source label may be turned into a target label ([3](#reference)).

## Randomizing 

It is possible to assign one of multiples labels to a single source. To achieve this simply specify the same source multiple times with different targets. By doing so for every input face or label tagged with a the source label, a random target label will be chosen. An example of this can be found [here](Examples#Random-Rename).
