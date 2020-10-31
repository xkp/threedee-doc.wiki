## Reference

![reference](https://i.imgur.com/sJVy1kO.png)   

1. Click the logo button to bring up the last render, no processing is performed.
2. Click the logo text to go back to the management page.
3. Click the render button to build a 3d model out of your current project. Alternatively, press CTRL+Space.
4. The toolbar, provides common actions to be performed on the current selection. 
5. The main editing area, displays the current editor.
6. The [asset panel](Asset-Panel), manages the assets.
7. The editor pane, displays an editor that compliments the main editor.
8. The status bar, text will appear in the lower left corner as needed.
9. The busy indicator, while any server processing is happening, a spinning icon will appear on the lower right corner.

## Introduction

The threedee.io editor manages the complex graph of information that makes a threedee model. As a procedural modeler, the editor manages all the metadata associated with the "procedure" of creating 3D structures. Simplistically, we can separate this metadata in code and assets. The code is a graph of geometric operations that progressively transform an initial geometry into a complex 3D model. These operations also use one or more assets. Additionally, a function can import several other helper functions and use them freely in their code.  Together, this graph and the assets make up a function.

Because of the open-ended definition of a function, you can also use a project to serve as a function in another project or function.

For example, if you have created a model for a specific type of window you have in mind then that is not enough to be a project by itself. That said, it's very likely you would also want to use that again for a different project. You can create this window as a function and share it between many models (and team mates!) to avoid duplicating the effort of creating a window. In addition, if the window itself changes you can come back integrate the new function in to your models.

The editor is organized in the traditional 3 pane layout. All assets are managed by an [asset tree](asset-panel) located to the left ([6](#reference)), a main editor in the middle ([5](#reference)) and a context dependent editor pane to the right ([7](#reference)). A toolbar on top ([4](#reference)) offers context aware actions for the current selection.

The editor also provides a workflow and remembers how you get to each page, returning from where you came. For instance, a user might need to edit an asset whose editor will appear in the main area. This new editor is stacked on top of the existing one and, once closed, will return the user to the previous task.

See the following topics for more detailed explanations:
* [Modeling](Modeling)
* [Function Editor](Function-Editor)
* [Asset Panel](Asset-Panel)
* [Render Editor](Render-Editor)
