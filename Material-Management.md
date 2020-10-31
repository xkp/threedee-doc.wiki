## Reference

![function management screenshot](https://i.imgur.com/2iEb4gq.png)

1. The material or style's name.
2. The material or style's available actions via menu.
3. The style icon, clicking this area will open the [style](#creating-styles) dialog.
4. The material's colored icon, clicking this area will open the [material](#creating-materials) dialog.
5. Click to export the material or style as a .3dm file.
6. Click to clone the material or style, a dialog asking for a new name will appear.
7. Click to delete the material or style.

Materials provide you with a way to color your geometries. You can use our simple material system and let us generate, for you, an infinite variety of possible materials. This whole process is encompassed in a style which is inspired by styles found in CSS (cascading style sheets). 

A style pairs a name (class, in css), such as "glass" with several materials. When an style is applied to a particular variation, a single random material is chosen for each class and applied into any geometry with said class. This ensures you get a 3d model with distinct materials. All materials in a single style should match among themselves so each combination is appropriate (or good looking) for any variation. You will end up with several styles that can be applied to any model that matches your naming convention.

The simple material system uniquely enables you to work with your favorite material system, such as 3D Studio Max, Unity, etc, rather than forcing to you to learn yet another proprietary material system. You'll find there is always enough information to allow you to integrate your favorite supported rendering back-end.

## Creating Materials

Create a material by clicking on the plus icon ![create material icon](https://i.imgur.com/gxr7Pho.png), selecting "Material" on the context menu that pops. The material dialog will appear:

![material dialog](https://i.imgur.com/j2WjFyr.png)

1. The material's name
2. The material's color, it will be used for rendering in-app and in combination with the material's template, when applies.
3. A template material on a specific rendering backend (such as Blender, Unity, etc) representing this material.
4. Material properties, these are in flux and are likely to change.

## Creating Styles

Create a material by clicking on the plus icon ![create material icon](https://i.imgur.com/gxr7Pho.png), selecting "Style" on the context menu that pops. The style dialog will appear:

![style dialog](https://i.imgur.com/B0J2E4R.png)

1. The style's name
2. Type a name and click the plus sign or hit enter to add a class.
3. The name for classes already added.
4. The list of materials for any given class. Clicking the row will present a list of existing materials.
5. A multiple selection list to choose materials to add or remove from a class.
6. Click to remove a class from the style.

## Importing Materials and Styles

Material are imported as a .3dm file. To import click on the chevron icon ![import project icon](https://i.imgur.com/U5BZp00.png) to open the file import dialog pictured below. Select your file and click OK.

## Editing Materials and Styles

Click on the central area of any style or material tile such as the one shown as (3) in the [Reference](#reference) section. The [material](#creating-materials) and [style](#creating-styles) dialogs will appear on editing mode.

