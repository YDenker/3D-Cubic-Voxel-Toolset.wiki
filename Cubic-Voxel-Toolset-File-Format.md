# Cubic Voxel Toolset File Format (.cvt)

This format is for exporting a simplified description of an 3D object containing only cubes. It is smaller then a .obj file because it operates per cube and not per vertex.

***

The format structure is as follows:

`document beginning`\
\#1 `name`,`dimension`,`cubeAmount`\
\#2-n `coordinate`,`faces`,`RGBAcolor`\
`document ending`

### HEADER:
`name` the name of the mesh\
`dimension` length of the edge of each cube\
`cubeAmount` how many surface cubes this mesh has
### BODY:
`coordinate` the coordinate of the cube\
`faces` what faces are visible [up,down,front,back,left,right]\
`RGBAcolor` red,blue,green and alpha channel

***

Additionally the format for the Vermillion game engine is a bit different to optimize file size. It will be binary coded as a .vmi file.\
The format for each entry as a .vmi file is as follows:\
`name` string\
`dimension` float\
`cubeAmount` int32\
`coordinate` int16[3]\
`faces` unsinged char\
`rgbcolor` unsinged char[4]