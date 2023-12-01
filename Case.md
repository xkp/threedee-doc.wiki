## Reference

![reference](https://i.imgur.com/Y7P5Vtn.png)   

1. new case selector
2. case list

## Introduction

The case instruction classifies its input faces according to user-defined criteria. Cases are defined by expressions and are evaluated in order, these expression can use project's variables and bindings. Each case has a corresponding output that will reflect all input faces that match the case's expression.

New cases are added using [(1)](#reference) and can be deleted from the list [(2)](#reference). An example can be found [here](Examples#Basic-Case).

For more information, see our official lessons: https://www.youtube.com/watch?v=4xtfvOVqVaY&ab_channel=ThreedeeInc

#### Bindings

A binding is a local variable created per input, the value of that variable reflects an aspect of the input face that is chosen by the user. Bindings have a dedicated tab on the case instruction that looks like this:

![bindings](https://i.imgur.com/bIwxfuy.png) 

The available bindings are:   

* To Length: Bind a variable name to the length of an edge.
* To Area: Bind a variable name to the area of a face.
* To Segment Distance: Bind a variable name to the distance between two edges.
* To Angle Between Edges: Bind a variable name to the angle between two edges.
* Is Edge Opposite: Set a variable to "true" based on edge opposition.
* Is Adjacent To: Set a variable to "true" based on edge adjacency.
* To Label Count: Bind a variable name to amount of edges matching a condition.
