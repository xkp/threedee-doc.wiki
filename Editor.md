## Reference

![reference](https://i.imgur.com/rSjtqwq.png)   

1. The Main Menu.
2. The Toolbar.
3. The Sidebar.
4. Project options. 
5. The main editing area.

## Introduction

The threedee.io editor manages the complex graph of information that makes a threedee model. As a procedural modeler, the editor manages all the metadata associated with the "procedure" of creating 3D structures. Simplistically, we can separate this metadata in code and assets. The code is a graph of geometric operations that progressively transform an initial geometry into a complex 3D model. These operations also use one or more assets. Additionally, a function can import several other helper functions and use them freely in their code.  Together, this graph and the assets make up a function.

Because of the open-ended definition of a function, you can also use a project to serve as a function in another project or function.

For example, if you have created a model for a specific type of window you have in mind then that is not enough to be a project by itself. That said, it's very likely you would also want to use that again for a different project. You can create this window as a function and share it between many models (and team mates!) to avoid duplicating the effort of creating a window. In addition, if the window itself changes you can come back integrate the new function in to your models.

The editor is organized in the traditional 2 pane layout. The Sidebar ([3](#reference)) manages all assets and operations, in particular providing editing capabilities to the selected objects in the "Tools" tab. A main editor takes the rest of the space ([5](#reference)) and a context dependent  toolbar on top ([4](#reference)). A main menu ([1](#reference)) is constant regardless what is being edited.

The editor keeps a stack of editors in top of the function editor with all the assets you are currently editing. For instance, a user might need to edit an asset whose editor will appear in the main area. This new editor is stacked on top of the existing one and, once closed, will return the user to the previous task. 

See the following topics for more detailed explanations:

* [Main Menu](Main-Menu)
* [Sidebar](Asset-Panel)
* [Function Editor](Function-Editor)
* [Render Editor](Render-Editor)
* [Modeling](Modeling)
