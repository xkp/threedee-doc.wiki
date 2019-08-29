## Reference

![reference](https://i.imgur.com/jHi3qKB.png)   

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

The threedee.io editor manages the complex graph of information that makes a threedee model. As a procedural modeler, the editor manages all the metadata associated with the "procedure" of creating 3D structures. Simplistically, we can separate this metadata in code and assets. The code is a graph of geometric operations that progressively transform an initial geometry into a complex 3D model. These operation may use one or more assets. Together we refer to it as "function".

To manage this function, the editor is organized in the traditional 3 pane layout. All assets are managed by an [asset tree](Asset-Panel) located to the left ([6](#Reference)), a [main editor](#Main-Editor) in the middle ([5](#Reference)) and a context dependent pane to the right ([7](#Reference)). A toolbar on top ([4](#Reference)) offers context aware actions for the current selection.

The editor stacks user actions as they are performed. For instance, when working on the code; a user might need to edit an asset which editor will appear on the main area. The new editor is stacked on top of the existing one and, once closed, will return the user to the previous task.

Context aware elements in the UI will appear or not based first on the editor on top and the current selection in such editor. For instance, the right pane will help manage the main editor while the toolbar will display actions specific to the selected item. Note that the asset panel is not context aware and always displays the assets for the current function.

Every threedee.io project is a function as defined as code plus assets. However, not all functions are projects: imagine a type of window you modeled. It is not enough to be a "project" by itself but you wouldn't want to model it again for a different project. Instead, a function might import several other helper functions and use them freely in their code. This applies to both projects and reusable functions. 

Please check the following topics for in-depth explanations:
* [Functions](Functions)
* [Function Editor](Function-Editor)
* [Asset Panel](Asset-Panel)
