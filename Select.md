## Reference

![reference](https://i.imgur.com/ieQ5Gtm.png)   

1. mode selector
2. add control. In label mode, add available labels otherwise adds conditions
3. list of labels and its actions

## Introduction

The select instruction will filter and re-route an input geometry into several outputs allowing custom processing for different spaces. The select instruction works in two modes: by label, which is by far the most used, faces are filtered (or selected) by their label.

A second mode works by general condition matching and the outputs are sent over 2 different but standard outputs: "output" for the faces matching the conditions and "else" for those that doesn't. These 2 outputs can be added by clicking their respective buttons on the toolbar. 

This technique is useful when you have similar faces (usually from a previous label select) and you would like to discriminate by segment size or any other physical property. For instance: "out of these 10 faces select the ones that are bigger than 10x10".

### Output limits 

Another way to separate a set of primitives is by doing it randomly. You may direct the select instruction to output a certain number of faces and send the rest over the "else" output. This functionality is currently located in the "Advanced" tab.