## Introduction

In this page you will find an incomplete and ever growing list of examples to help you master threedee techniques.

* [Tutorial](#tutorial)
* [Repeat By Amount](#repeat-by-amount)
* [Repeat By Length](#repeat-by-length)
* [Select By Condition](#select-by-condition)
* [Extrude by Profile](#extrude-by-profile)
* [Extrude by Label](#extrude-by-label)
* [Extrude Multiple](#extrude-multiple)
* [Basic Inset](#basic-inset)
* [Basic Choose](#basic-choose)
* [Random Choose](#random-choose)
* [Random Rename](#random-rename)
* [Merge Faces](#merge-faces)
* [Merge Edges](#merge-edges)
* [Merge Advanced](#merge-advanced)
* [Basic Instance](#basic-instance)
* [Basic If](#basic-if)
* [Basic Case](#basic-case)
* [Basic Loop](#basic-loop)

## Tutorial
<table>
  <tr>
    <td><img src="https://i.imgur.com/LJmc4YV.png"/></td>
    <td>A simple house model showing the Cut-Select-Extrude cycle.</td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Chimney.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Chimney.3de
        </a> 
    </td>
  </tr>
</table>

## Repeat By Amount
<table>
  <tr>
    <td ><img src="https://i.imgur.com/y3FRuZL.png"/></td>
    <td>
        A repeat cut that will only have 2 primary faces no matter its size. Start and end distances are shown in green while secondary distance is dark blue.
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Repeat-By-Amount.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Repeat-By-Amount.3de
        </a> 
    </td>
  </tr>
</table>

## Repeat By Length
<table>
  <tr>
    <td ><img src="https://i.imgur.com/RCZO8lS.png"/></td>
    <td>
        A repeat cut that will adjust to its size. Start and end distances are shown in green while secondary distance is dark blue.
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Repeat-By-Length.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Repeat-By-Length.3de
        </a> 
    </td>
  </tr>
</table>

## Select By Condition
<table>
  <tr>
    <td ><img src="https://i.imgur.com/ouBf7yL.png" width="300"/></td>
    <td>
        A select operation that finds the largest spaces available by looking for large edges labeled "east". An extrude is added at the end in order to verify the selection.
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Select-By-Condition.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Select-By-Condition.3de
        </a> 
    </td>
  </tr>
</table>

## Select By Amount
<table>
  <tr>
    <td ><img src="https://i.imgur.com/lCFSNbk.png"/></td>
    <td>
        A select operation that chooses one face randomly and redirects the rest through the else connector. Two extrudes were added at the end in order to verify the selection. Press "another" several times to see it vary.
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Select-By-Amount.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Select-By-Amount.3de
        </a> 
    </td>
  </tr>
</table>

## Extrude by Profile
<table>
  <tr>
    <td ><img src="https://i.imgur.com/YZmRoPZ.png"/></td>
    <td>
        An extrude operation based on a single profile.
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Extrude-By-Profile.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Extrude-By-Profile.3de
        </a> 
    </td>
  </tr>
</table>

## Extrude by Label
<table>
  <tr>
    <td><img src="https://i.imgur.com/uLD6PpF.png"/></td>
    <td>
        An extrude operation mixing 2 profiles.
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Extrude-By-Label.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Extrude-By-Label.3de
        </a> 
    </td>
  </tr>
</table>

## Extrude Multiple
<table>
  <tr>
    <td><img src="https://i.imgur.com/bbdgkP0.png"/></td>
    <td>
        An extrude operation merging separate faces.
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Extrude-Multiple.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Extrude-Multiple.3de
        </a> 
    </td>
  </tr>
</table>

## Basic Inset
<table>
  <tr>
    <td><img src="https://i.imgur.com/BaogLgf.png"/></td>
    <td>
        An inset operation over an irregular geometry. 
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Basic-Inset.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Basic-Inset.3de
        </a> 
    </td>
  </tr>
</table>

## Basic Choose
<table>
  <tr>
    <td><img src="https://i.imgur.com/IatlZep.png"/></td>
    <td>
        A simple choice between up and down. 
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Basic-Choose.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Basic-Choose.3de
        </a> 
    </td>
  </tr>
</table>

## Random Choose
<table>
  <tr>
    <td><img src="https://i.imgur.com/ULY8QbG.png"/></td>
    <td>
        Multiple up or down random choices on a grid.
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Random-Choose.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Random-Choose.3de
        </a> 
    </td>
  </tr>
</table>

## Random Rename
<table>
  <tr>
    <td><img src="https://i.imgur.com/nED0sZB.png"/></td>
    <td>
        An rename operation randomly renaming multiple faces. 
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Random-Rename.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Random-Rename.3de
        </a> 
    </td>
  </tr>
</table>

## Merge Faces
<table>
  <tr>
    <td><img src="https://i.imgur.com/sSlcRra.png"/></td>
    <td>
        Merging faces divided by a cut. 
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Merge-Face.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Merge-Face.3de
        </a> 
    </td>
  </tr>
</table>

## Merge Edges
<table>
  <tr>
    <td><img src="https://i.imgur.com/OjnxQmC.png"/></td>
    <td>
        Merging separate cuts with opposite labels. 
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Merge-Edge.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Merge-Edge.3de
        </a> 
    </td>
  </tr>
</table>

## Merge Advanced
<table>
  <tr>
    <td><img src="https://i.imgur.com/R1HujGc.png"/></td>
    <td>
        Merging separate extrudes to form a roof. 
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Advanced-Merge.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Advanced-Merge.3de
        </a> 
    </td>
  </tr>
</table>

## Basic Instance
<table>
  <tr>
    <td><img src="https://i.imgur.com/qprQvSk.png"/></td>
    <td>
        Instancing Suzanne, the blender monkey. 
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/suzanne.3de">
           https://github.com/xkp/threedee-doc/wiki/files/suzanne.3de
        </a> 
    </td>
  </tr>
</table>

## Basic If
<table>
  <tr>
    <td><img src="https://i.imgur.com/eNrogqK.png"/></td>
    <td>
        A function controlling whether to create tall or short structures. 
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Basic-If.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Basic-If.3de
        </a> 
    </td>
  </tr>
</table>

## Basic Case
<table>
  <tr>
    <td><img src="https://i.imgur.com/Rruf5nr.png"/></td>
    <td>
        Controlling height based on width. 
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Basic-Case.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Basic-Case.3de
        </a> 
    </td>
  </tr>
</table>

## Basic Loop
<table>
  <tr>
    <td><img src="https://i.imgur.com/WFUcU6B.png"/></td>
    <td>
        A recursive random quad subdivision up to 5 levels. 
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <a href="https://github.com/xkp/threedee-doc/wiki/files/Basic-Loop.3de">
           https://github.com/xkp/threedee-doc/wiki/files/Basic-Loop.3de
        </a> 
    </td>
  </tr>
</table>



