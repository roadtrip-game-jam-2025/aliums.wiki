# Face
### Blender
Face and components are under "Face" collection in Character_Base.blend, like so:

![image](https://github.com/user-attachments/assets/b5794e95-7729-4a57-bfab-736405f0ed78)

We probably won't need to update the whole-ass face maybe ever, because to change expressions and features we can just update those materials.

### Godot
Face components are in CharacterPieces > Faces

Materials and textures are named as follows:

![image](https://github.com/user-attachments/assets/2cbafc53-34bc-421a-8856-b054d8824e7e)

* Materials are set up with Transparency set to Alpha, and Albedo using the texture loaded in from the Textures folder above.
* Textures are 128 square, and are created in Blender in Texture Paint mode (set to "Erase Alpha" to erase alpha, and to "Add Alpha" to add it in) or really any 2D software.



***

# Hair

### Blender
In Blender, Hair is set to (0, 0, 0) like so.

![image](https://github.com/user-attachments/assets/8d6b4ed7-46bc-4477-a63f-b9b230722192)

To export:
* Make sure it has only the one actual "Main" material assigned
* Select mesh,  Export >  glTF 2.0 (.glb, .gltf), make sure under "Include" check Selected Objects under "Limit to:"

### Godot

Hair components are in CharacterPieces > Hair

To import:
* Import GLB, create new inherited scene called the same name with "_Positioned" after it
* Open up `Character.tscn` for testing and positioning

Hair is a child of `HeadBoneAttachment3D` (which is a `BoneAttachment3D` node), like so:

![image](https://github.com/user-attachments/assets/462324bd-93da-4665-be01-06d7962c1888)

3. Drag in your new "*_Positioned" scene as a child of `HeadBoneAttachment3D`
4. Adjust positioning in the "*_Positioned" scene (not in the `Character.tscn`), checking back and forth between `Character.tscn` and `Name_Positioned.tscn` as needed. Once positioning is where you want, save and get rid of your test hair


# Top and Bottoms
### Blender

Each outfit piece will be named Outfit*_Top or Outfit*_Bottom, i.e. OutfitB_Top etc.

Outfits and characters are created in T-pose like this:

![image](https://github.com/user-attachments/assets/f3db5e02-adc8-49f1-8036-278347f4ab6a)

Instead of using UV mapped textures, we're using [vertex colors](https://docs.blender.org/manual/en/2.81/sculpt_paint/vertex_paint/editing.html) because they're simpler to do and can be quickly iterated on.

If the vertex colors don't want to combine nicely in separate meshes and get messed up, check the Color Attributes tab and make sure there's just one called Attributes; if there's more, get rid of them before combining.

![image](https://github.com/user-attachments/assets/7f0fda11-6be8-4929-b1fe-6797a7366b79)

The Outfit Top and Bottom pieces will have Blendshapes/Shape keys set up - Base is called `Basis`, and `LargerCharacterSize `increases the character's size something like this:

![shapekeys-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/9f1950d2-ecb9-47c9-b39c-0d4e9952d003)

(Carrie notes: Needs refining; needs to match exactly at waist)

After you create an outfit in T-pose like the above, you need to skin it to match the skeleton we're using. First, I recommend combining the top and bottom pieces together into one mesh, and also welding/merging vertices along areas of intersection (edges of clothes to skin)    

To skin a mesh, import it into `Character_Animations_Retargetted_Skinned.blend`; select the mesh(es) you are wanting to skin, then shift select the top of the Armature, then go Object > Parent > With Automatic Weights and fix that up.

(Carrie note: Can I use the same skin/limbs from the base mesh, already weight painted and skinned?
Carrie 2 note: Yes! Just parent without automatic weights; it's weird though)

To export, you have to also export the armature for the skinning to work. Just have it + the outfits you want to export visible and choose "Visible Objects" under "Include"

![image](https://github.com/user-attachments/assets/61839c82-9261-4528-a478-ce7385eb48b4)


### Godot

2/10: To add new meshes to  the current code, add to CharacterPieces

There might be a better way to import into Godot, but I found the skinning only worked when I imported the entire armature + meshes + poses, then checked the "Skip import" checkbox for the animation player like this:

![image](https://github.com/user-attachments/assets/a11c6800-ff9a-4bc7-899e-bbee533ecfe4)

To set up the meshes separately, I checked "Enabled" under "Save to File" and save each mesh as its correct name in its correct location in Godot:

![image](https://github.com/user-attachments/assets/099738d0-d21c-4c54-9a96-4cf3b40b3dd5)

**When done setting up mesh names, click “Reimport” at bottom!**

***

# Shoes
### Blender
Similar to hair, but left and right shoes are exported separately because...

### Godot
In Godot they're parented to `RightFootBoneAttachment3D` and `LeftFootBoneAttachment3D` like hair!
Make sure you drag them into the scene to test this out without having these bones selected, or else they'll get fucky

![image](https://github.com/user-attachments/assets/46a88bcf-6a9b-453e-82c9-782d5ee94da7)



# Animation
Animations are created using Mixamo and retargetted to work on the same skeleton, based on [this method](https://www.youtube.com/watch?app=desktop&v=oA3N9o6O_vk&t=0s)

You need the Rokoko plugin/add-on to retarget like this.

Notes I took from this video:
* Export from Mixamo FBX 30 frames per second, no skinning
* On import, check Automatic bone orientation
* Rename object and animation in outliner
* In Rokoko section, choose [new anim] as source and [existing anim] as target (or whatever), click “Build bone list” and then “Retarget animation”
* Open NLA editor, push down (press weird little button) for retargetted animation
* Mute (uncheck) [new anim]
* Delete original [new anim] animation from outliner
* To export, select all anime in NLA editor (and have them checked), choose GLTF and Selected Objects 
* Double click on export, make new inherited scene
* Select animation player, make sure both imported 

If Rokoko plugin complains about bone names, that means they might be wrong like this:

![image](https://github.com/user-attachments/assets/46fd6144-56d1-4567-bb94-fb8feff03903)

To fix that you have to select the right side box and click the correct name that comes up in the dropdown, NOT type it in

Originally I retargetted all animations to the Walking animation, so let's keep doing that.

If extra unneeded animations remain when you import, you can delete using [this](https://www.katsbits.com/codex/orphan-data/)method 