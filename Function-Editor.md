## Reference

![reference](https://i.imgur.com/iipAJ30.png)   

1. A node representing an instruction.
2. Inputs.
3. Outputs.
4. Node creation menu
5. Function menu.
6. Instruction list.
7. A function instance.

## Introduction

While the [Sidebar](sidebar) manages assets, code is managed using the function editor. The code is organized as a connected graph of instructions, each represented as a visual node ([1](#reference)). Each node contains inputs ([2](#reference)) and outputs ([3](#reference)) through which geometry moves until all reachable instructions are executed and the final result is the function's geometry.

When active, the function editor uses the sidebar's tool tab to display all functions and tools. See [Function Tools](#function-tools).

The following topics will be discussed in following sections:

* [Managing Instructions](#managing-instructions)
* [Creating Instructions](#creating-instructions)
* [Function Tools](#function-tools)
* [Creating Functions](#creating-functions)
* [Copy Paste](#copy-paste)

## Managing Instructions

The function editor manages a connected graph made out of individual instructions and tries to be familiar to those with experience on node-based software. The following sub sections illustrate these mechanisms. It is worth noting that to be executed, nodes must be somehow connected to the input node, normally as a path of other nodes. Nodes that are not connected and hence will not be executed will be displayed transparent for ease of inspection. 

### working with nodes

* **To select a node:** click on it.
* **To edit a node:** double click on it.
* **To delete a node:** press "delete" while the node is selected or right click to show context menu.
* **To move a node:** drag a single node or a selection.
* **To select several nodes:** drag a rectangle from an empty area of the canvas.
* **To select nodes on the same "branch":** Click a node while holding the shift key.
* **To disable a node:** Right click to node to access the context menu, click on "Disable Node".

### working with connectors

* **To connect an output to an input:** Drag the output orange dot into the same are for the input
* **To break a connection:** Drag the input outside of its socket
* **To connect several outputs to an input:** Multiple outputs can be connected to a single input, or copies of the input can be created via the node's context menu.

## Creating Instructions
There are three ways to add instructions:
* **dragging connectors**: Drag an output connector into any space empty space in the canvas where you want the new instruction to appear. The menu depicted as ([4](#reference)) will appear, select the instruction you want created from the list. Alternatively, a sub-menu ([5](#reference)) will provide access to all registered functions.
* **dragging from the instruction bar**: All basic instructions have an icon on the instruction bar ([6](#reference)). Drag and drop anywhere on the canvas or on an connector to create a linked instruction.
* **dragging from the side bar**: All functions are listed in the sidebar. Drag and drop anywhere on the canvas or on an connector to create a linked instruction.

## Function Tools

![reference](https://i.imgur.com/jqjauDU.png)   

The "Tools" section of the editor contains function that are deemed useful for all modelers. These are regular threedee functions that are assigned the tag "TOOL" when exported. Every other function in the project is listed down in the editor. Tools and regular functions can be dragged into the canvas to be added.

## Creating Functions

Any chain of instructions can be made into a function. This is important because several operations need to be performed often and can be complex. A function allows to reuse the same code over and over again and reduces the complexity of your models. 

To create a function select the nodes intended to be part of it. Remember that clicking a node while the SHIFT key is pressed will selected all nodes connected to it going forward. Once selected, right click the selection for its context menu and click "Convert To Function". 

### managing assets for a new function

The nodes you intend to convert to functions will, more likely than not, reference assets in the asset tree. These will be transferred into the new function and the dialog pictured below will appear. For each of these assets three transferring options are provided:

* **Copy:** the asset will be created on the new function but will remain in its "parent" function.
* **Move:** the asset will be created on the new function but and deleted in its parent function.
* **Ignore:** the asset will remain in its parent function.

## Copy Paste

You may use the traditional CTRL+C, CTRL+V keys to copy and paste nodes and selection of nodes. You may copy nodes among different functions and in such case, the assets referenced by the nodes in the clipboard will be **copied** into the target function.
