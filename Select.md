## Reference

![reference](https://i.imgur.com/actc7po.png)   

1. mode selector
2. add control. In label mode, add available labels otherwise adds conditions
3. list of labels and its actions

## Introduction

The select instruction will filter and re-route an input geometry into several outputs allowing custom processing for different spaces. The select instruction works has several modes of filtering.

For more information, see our official lessons: https://www.youtube.com/watch?v=6uQm4iWRv44&t=45s&ab_channel=ThreedeeInc 

#### Select by Label

This is the most common mode and therefore the default one. The select instruction will take an arbitrary geometry and will filter it by label producing as many outputs as labels the user specify. Each result face set can be processed separately. An example can be found [here](examples#tutorial).

#### Select by Conditions

This mode allows the user to filter geometric primitives based on their characteristics. So far we can filter based on specific edges on a face. We can request the existence of edges of specific sizes and of certain topology. Under this mode, input will be filtered out of 2 outputs: "output" and "else", that contains the primitives that match and those who doesn't, respectively. You can find and example [here](examples#select-by-condition).

#### Select by Amount

This mode allows the user to filter geometric primitives into a set containing a certain amount of primitives and the rest. Which primitives go into each set is selected randomly. Under this mode, input will be filtered out of 2 outputs: "output" and "else" each representing the corresponding set. You can find and example [here](examples#select-by-amount).
