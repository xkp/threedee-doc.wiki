## Reference

![function management screenshot](https://i.imgur.com/2iEb4gq.png)

1. The material or style's name.
2. The material or style's available actions via menu.
3. The style icon, clicking this area will open the [style](#Creating-Styles) dialog.
4. The material's colored icon, clicking this area will open the [material](#Creating-Materials) dialog.
5. Click to export the material or style as a .3dm file.
6. Click to clone the material or style, a dialog asking for a new name will appear.
7. Click to delete the material or style.

Materials provide users with a way to color their geometries. Our product offers a purposely simple material system and concentrates the effort on *randomizing* materials. For this we offer the concept of style which was inspired by cascading style sheets (css) in web development. 

A style pairs a name (class, in css), such as "glass" with several materials. When an style is applied to a particular variation, a single random material is chosen for each class and applied into any geometry with said class. The result is a 3d model with distinct materials. All materials in a single style should match among themselves so each combination is appropriate (or good looking) for any variation. A user will end up with several styles that can be applied to any model as long as a naming convention is followed.

We differ from most 3D modeling software in that we do not provide a complicated, feature rich material system. We felt there were too many of those to invent a new one. Instead, we have chosen to work with third party systems such as 3D Studio Max, Unity, etc. This will work by specifying enough information in our materials to be able to substitute them for "real" materials defined in third party rendering backends that are supported.

## Creating Materials

Create a material by clicking on the plus icon ![create material icon](https://i.imgur.com/gxr7Pho.png), selecting "Material" on the context menu that pops. The material dialog will appear:

![material dialog](https://i.imgur.com/t2RwEQW.png)

1. The material's name
2. The material's kind, to be deprecated
3. The material's color, it will be used for rendering in-app and in combination with the material's template, when applies.
4. A template material on a specific rendering backend (such as Blender, Unity, etc) representing this material.

## Creating Styles

Create a material by clicking on the plus icon ![create material icon](https://i.imgur.com/gxr7Pho.png), selecting "Style" on the context menu that pops. The style dialog will appear:

![style dialog](https://i.imgur.com/TL3L3Pw.png)

1. The style's name
2. Type a name and click the plus sign or hit enter to add a class.
3. The name for classes already added.
4. The list of materials for any given class. Clicking the row will present a list of existing materials.
5. A multiple selection list to choose materials to add or remove from a class.
6. Click to remove a class from the style.

## Importing Materials and Styles

Material are imported as a .3dm file. To import click on the chevron icon ![import project icon](https://i.imgur.com/U5BZp00.png) to open the file import dialog pictured below. Select your file and click OK.

![file import dialog](https://i.imgur.com/1Wh129D.png)

## Editing Materials and Styles

Click on the central area of any style or material tile such as the one shown as (3) in the [Reference](#Reference) section. The [material](#Creating-Materials) and [style](#Creating-Styles) dialogs will appear on editing mode.

