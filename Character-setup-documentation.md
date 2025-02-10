# Face
### Blender
### Godot

***

# Hair

### Blender
In Blender, Hair is set to (0, 0, 0) like so.

![image](https://github.com/user-attachments/assets/8d6b4ed7-46bc-4477-a63f-b9b230722192)

To export:
1. Make sure it has only the one actual "Main" material assigned
2. Select mesh,  Export >  glTF 2.0 (.glb, .gltf), make sure under "Include" check Selected Objects under "Limit to:"

### Godot

To import:
1. Import GLB, create new inherited scene called the same name with "_Positioned" after it
2. Open up `Character.tscn` for testing and positioning

Hair is a child of `HeadBoneAttachment3D` (which is a `BoneAttachment3D` node), like so:

![image](https://github.com/user-attachments/assets/462324bd-93da-4665-be01-06d7962c1888)

3. Drag in your new "*_Positioned" scene as a child of `HeadBoneAttachment3D`
4. Adjust positioning in the "*_Positioned" scene (not in the `Character.tscn`), checking back and forth between `Character.tscn` and `Name_Positioned.tscn` as needed. Once positioning is where you want, save and get rid of your test hair


# Top
### Blender
### Godot

***

# Bottom
### Blender
### Godot

***

# Shoes
### Blender
### Godot

***
