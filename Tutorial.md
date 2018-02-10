# Older Version

|Version|Link|
|---|---|
|5.0|This Page|
|4.5|[Tutorial](https://github.com/nutti/Magic-UV/wiki/Tutorial/64c9b46571c38ebc58fe46323a90aef0677adf49)|
|4.2|[Tutorial](https://github.com/nutti/Magic-UV/wiki/Tutorial/89625d28e1890786c9cad7e5211283f46db7714b)|
|4.1|[Tutorial](https://github.com/nutti/Magic-UV/wiki/Tutorial/16fe94b91fb032607f66562117168f753d79a855)|
|4.0|[Tutorial](https://github.com/nutti/Magic-UV/wiki/Tutorial/f7d6a7f8a9b71af30cad8597ea677daea72e9aa0)|
|3.2|[Tutorial](https://github.com/nutti/Magic-UV/wiki/Tutorial/8145a4cea0e6cee5a5702653a25be6eba6ba5c17)|

# Copy/Paste UV Coordinates

*Location: 3D View in Edit Mode*

Copy/Paste UV among same/different object's faces.

[![](http://img.youtube.com/vi/YB2ykesaKi8/0.jpg)](https://www.youtube.com/watch?v=YB2ykesaKi8)

## Default

1. Select face which UV will be copied
2. Press key **U**
3. Click **Copy/Paste UV** > **Copy UV** > **[Default]**
4. Select face which UV will be pasted
5. Press key **U**
6. Click **Copy/Paste UV** > **Paste UV** > **[Default]**
7. *(optional)* You can flip or rotate UV from tool-shelf option

## Between specified UV maps

1. Select faces which UV will be copied
2. Press key **U**
3. Click **Copy/Paste UV** > **Copy UV** > (UV map you want to copied)
4. Select faces which UV will be pasted
5. Press key **U**
6. Click **Copy/Paste UV** > **Paste UV** > (UV map you want to pasted)
7. *(optional)* You can flip or rotate UV from tool-shelf option

# Copy/Paste UV Coordinates (by selection sequence)

*Location: 3D View in Edit Mode*

Copy/Paste UV among same/different object's faces.  
Sequence of copy/paste depends on sequence of face selection.

[![](http://img.youtube.com/vi/8XtxBE7i8NA/0.jpg)](https://www.youtube.com/watch?v=8XtxBE7i8NA)

## Default

1. Select faces which UV will be copied  
(You can select more than two faces)
2. Press key **U**
3. Click **Copy/Paste UV** > **Copy UV (Selection Sequence)** > **[Default]**
4. Select faces which UV will be pasted  
(You **MUST** select same number of face to be copied)
5. Press key **U**
6. Click **Copy/Paste UV** > **Paste UV (Selection Sequence)** > **[Default]**
7. *(optional)* You can flip or rotate UV from toolshelf option

## Between specified UV maps

1. Select faces which UV will be copied  
(You can select more than two faces)
2. Press key **U**
3. Click **Copy/Paste UV** > **Copy UV (Selection Sequence)** > (UV map you want to be copied)
4. Select faces which UV will be pasted  
(You **MUST** select same number of face to be copied)
5. Press key **U**
6. Click **Copy/Paste UV** > **Paste UV (Selection Sequence)** > (UV map you want to be pasted)
7. *(optional)* You can flip or rotate UV from toolshelf option

# Copy/Paste UV Coordinates (Among same objects)

*Location: 3D View in Object Mode*

Copy/Paste UV among objects.  
Objects must be same topology.

[![](http://img.youtube.com/vi/mLzkQsiv3qA/0.jpg)](https://www.youtube.com/watch?v=mLzkQsiv3qA)

1. Select object whose UV coordinates will be copied
2. Click **Object** > **Copy/Paste UV** > **Copy UV** > (UV map you want to be copied)
3. Select object whose UV coordinates will be pasted  
(You can select more than 2 objects)
4. Click **Object** > **Copy/Paste UV** > **Paste UV** > (UV map you want to be pasted)  
(If object does not have UV map, default UV map is selected)

# Flip/Rotate UVs

*Location: 3D View in Edit Mode*

Flip or rotate UV.

[![](http://img.youtube.com/vi/qp2Kn1fN96Q/0.jpg)](https://www.youtube.com/watch?v=qp2Kn1fN96Q)

1. Select faces which UV will be flipped/rotated.
2. Press key **U**
3. Click **Flip/Rotate UV**
4. You can flip or rotate UV from toolshelf option

# Transfer UV

*Location: 3D View in Edit Mode*

Copy/Paste UV among objects with same topology.

[![](http://img.youtube.com/vi/rbP0hExl3Zc/0.jpg)](https://www.youtube.com/watch?v=rbP0hExl3Zc)  
[![](http://img.youtube.com/vi/p1W6jugsyZw/0.jpg)](https://www.youtube.com/watch?v=p1W6jugsyZw)  
[![](http://img.youtube.com/vi/LicrCKTV5kM/0.jpg)](https://www.youtube.com/watch?v=LicrCKTV5kM)  

1. Select **2 adjacent faces** to determine the direction of the UV-mapping that will be copied
2. Press key **U**
3. Click **Transfer UV** > **Transfer UV Copy**
4. In an another mesh, that have the same count of visible faces, select 2 adjacent faces to specify the direction of the pasted UV-mapping.
5. Press key **U**
6. Click **Transfer UV** > **Transfer UV Paste**
7. (*optional*) In both meshes you can hide (key **H**) all faces where the UV-mappings should not be altered.
    * If you leave in the destination mesh multiple isles (with the same count of faces) unhidden and 2 faces selected, the UV-mapping will be transferred to each isle.

## Transfer UV to multiple meshes

[![](http://img.youtube.com/vi/ddq1J_y1RMc/0.jpg)](https://www.youtube.com/watch?v=ddq1J_y1RMc)  

## Transfer UV for unhidden only

[![](http://img.youtube.com/vi/WPtzYej6n0Y/0.jpg)](https://www.youtube.com/watch?v=WPtzYej6n0Y)

# Manipulate UV with Bounding Box in UV Editor

*Location: Image Editor in Edit Mode*

UV editing with Bounding Box in Image/UV Editor which likes Photoshop/GIMP's Bounding Box transformation.

[![](http://img.youtube.com/vi/6PgKoNmn0Jo/0.jpg)](https://www.youtube.com/watch?v=6PgKoNmn0Jo)

1. Enable **Enable feature: UV Bouding Box** from add-on preference
2. Press **Display UV Bounding Box** on property window in UV/Image Editor
3. Manipulate UV by Bounding Box (Manipulation follows the Photoshop/Gimp Bounding Box rules)
4. Press **Hide UV Bounding Box** to stop manipulation

# Move UV from 3D View

*Location: 3D View in Edit Mode*

Move UV with mouse in 3D View.  
This feature is based on below add-on.  
[ADDON: Move the UV from the 3D view](https://blenderartists.org/forum/showthread.php?256424-ADDON-Move-the-UV-from-the-3D-view)

[![](http://img.youtube.com/vi/l9j6cT5R51Q/0.jpg)](https://www.youtube.com/watch?v=l9j6cT5R51Q)

1. Press key **U**
2. Click **Move the UV from 3D View**
3. Press **mouse left button** to start
4. Move UV by moving mouse
5. Press **mouse left button** to stop / Press **mouse right button** to cancel

# Texture Projection

*Location: 3D View in Edit Mode*

Project texture to mesh in View3D mode.

[![](http://img.youtube.com/vi/iQKsTiOoWTY/0.jpg)](https://www.youtube.com/watch?v=iQKsTiOoWTY)

1. Enable **Enable feature: Texture Projection** from add-on preference
2. Select faces which will be projected
3. Press **Start** on property of **Texture Projection** in View3D to start
4. Select Image which will be projected to faces
5. (optional) You can change texture magnitude and transparency
6. Press **Project** to project texture to selected faces
7. Press **Start** to stop

# Pack UV (with same UV island packing)

*Location: Image Editor in Edit Mode*

Integrate same island's shape when Island Packing is done.

[![](http://img.youtube.com/vi/9gEK6hYdMFs/0.jpg)](https://www.youtube.com/watch?v=9gEK6hYdMFs)

1. Select faces whose UVs will be packed
2. Press **UVs** > **Pack UV** in UV/Image Editor to start packing

# Texture Lock

*Location: 3D View in Edit Mode*

This is same feature as "Preserve UVs" on 3dsmax.  
Preserve UVs when you edit mesh.

## Default

[![](http://img.youtube.com/vi/DSoeIm4eP7Y/0.jpg)](https://www.youtube.com/watch?v=DSoeIm4eP7Y)

1. Select vertices/edges/faces which you want to preserve UV
2. Press key **U**
3. Click **Texture Lock** > **Start**
4. Transform vertices/edges/faces
5. Press key **U**
6. Click **Texture Lock** > **Stop**

## Interactive mode

[![](http://img.youtube.com/vi/id4Satyi6c4/0.jpg)](https://www.youtube.com/watch?v=id4Satyi6c4)

1. Select vertices/edges/faces which you want to preserve UV
2. Press key **U**
3. Click **Texture Lock** > **Texture Lock Start (Interactive mode)**
4. Transform vertices/edges/faces
5. Press key **U**
6. Click **Texture Lock** > **Texture Lock Stop (Interactive mode)**

# Mirror UV

*Location: 3D View in Edit Mode*

Copy/Paste UV mirrored.  
This feature is based on below add-on.  
[Addon: Copy UVs from Mirror](http://blenderaddonlist.blogspot.jp/2015/05/addon-copy-uvs-from-mirror.html)

[![](http://img.youtube.com/vi/SpgoLsnbc-I/0.jpg)](https://www.youtube.com/watch?v=SpgoLsnbc-I)

1. faces which you want to mirror UV
2. Press key **U**
3. Click **Mirror UV**

# World Scale UV

*Location: 3D View in Edit Mode*

Scale UVs along with mesh size.  
This feature is based on below add-on.  
[[Addon] World Scale UV](https://blenderartists.org/forum/showthread.php?275652-Addon-World-Scale-UV)

[![](http://img.youtube.com/vi/S876GhnIddU/0.jpg)](https://www.youtube.com/watch?v=S876GhnIddU)

1. Select face whose scale will be measured.
2. Press **U** key.
3. Execute **World Scale UV** > **Measure**
4. Select face which will apply world scale UV.
5. Press **U** key.
6. Execute **World Scale UV** > **Apply**

# Unwrap Constraint

*Location: 3D View in Edit Mode*

Keep U or V coordinate when you unwrap UV.  
It is similar to Maya's Unfold Constraints.

[![](http://img.youtube.com/vi/aI6Bt2KEfF8/0.jpg)](https://www.youtube.com/watch?v=aI6Bt2KEfF8)

1. Select faces which you want to unwrap
2. Press key **U**
3. Click **Unwrap Constraint**

# Preserve UV Aspect

*Location: 3D View in Edit Mode*

Preserve UV aspect when you change texture.

[![](http://img.youtube.com/vi/A-gIQngE1i4/0.jpg)](https://www.youtube.com/watch?v=A-gIQngE1i4)

1. Select face you want to paste UV
2. Press key **U**
3. Click **Preserve UV Aspect** > (Target image you want pasting to)

# UVW Map

*Location: 3D View in Edit Mode*

Realize UVW Mapping.

[![](http://img.youtube.com/vi/nmxt2jg4lHE/0.jpg)](https://www.youtube.com/watch?v=nmxt2jg4lHE)

1. Select face you want to adapt UVW mapping
2. Press key **U**
3. Click **UVW** > **Box Map** or **Best Planer Map** (Select algorithm which you want to adapt)