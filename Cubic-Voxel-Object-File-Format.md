# Cubic Voxel Object File Format (.cvo)

This format is for exporting a simplified description of an 3D object containing only cubes. It is smaller then a .obj file because it operates per cube and not per vertex.

***

The format structure is as follows

`document beginning`

\#1 `name`,`dimension`,`cubeAmount`,`hasColor`,`hasTexture`\
_e.g. dog,5,120,1,0_\
\#2-n `coordinate`,`faces`*,`rgbcolor`,`texture`**\
_\*[up,down,front,back,left,right]_\
_\*\* [uvs for each face]_\
_e.g. [1,1,3],[1,1,1,0,0,1],[255,128,128],[]_

`document ending`