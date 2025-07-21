QSpot engine works with md5 models only. Download this plugin for blender.

In Object Data Proporties change MD5 Export setup bone layer to 1.
Make new collection. Name of collection is an export name. 
All meshes must have armature modificator. Only one armature allowed.
1. Each vertex of mesh must have none of zero-weighted group assigned.
2. Apply all transforms to all objects.
3. If foots of your model on z=0 then transpose down by 24 units model. Model origin is (0 0 24).
4. Face your model on positive y axe.
5. Material name is a name of shader in .md5mesh file. Shader is just your texture name. Name your textures like this: nameXX_YY.png where XX is skin number (00 default) and YY is for animation maybe.
6. One m in blender = one unit in Quake.
7. Animation start and end in blender defines first frame to export and last.