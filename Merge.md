## Reference

![reference](https://i.imgur.com/Sy1GMmB.png)   

1. method selector
2. method options

## Introduction

The merge instruction is multi-faceted: it can be used to repair, join or reattach geometry depends on the chosen method. It is important to know that in thredee, as geometry goes through multiple operations it detaches from its neighbors. In other words, connectivity is lost which might be important at some point in the future. Also, undesirable topologies may appear from time to time such as vertices too close to each other or duplicated. Use a merge instruction in these cases.

For more information, see our official lessons: https://www.youtube.com/watch?v=cFIlAPcLiHU&ab_channel=ThreedeeInc

Merge has three modes ([1](#reference)) that determine the operations performed on the input geometry:

#### Edges

All overlapping edges will be joined in a single, connected geometry. This method offers options to join vertices and colineal segments. When joining vertices, all vertices that are very close to another one will be fused into a single vertex whenever possible. One important use of merge is the transfer of opposite labels. When assigning opposite labels (say, on a cut), the original neighbors edges that did not participate in the cut will not receive the proper label, a merge operation will join both geometries and restore the label.

#### Faces

All interior edges (i.e those who are not borders) will be simplified, by default this operation does not respect labels but an option is provided to do so. Colineal edges, either pre-existing or created by the operation can be removed if the user chooses so.

#### Advanced

This is simply a way to merge edges and faces at the same time.