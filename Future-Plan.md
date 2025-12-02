Starting with the experimental script [goofy_importer.py](https://github.com/endersaka/bvh-reader-2/blob/1f9fc27b604e4df12575fdb3a88fdfea4b51289c/blender/script/goofy_importer.py), and its first "fully" working version, introduced with [this pull request](https://github.com/endersaka/bvh-reader-2/pull/6), I start to have some base code.

Using Antlr4, I generated the classes [`BVHLexer`](https://github.com/endersaka/bvh-reader-2/blob/1f9fc27b604e4df12575fdb3a88fdfea4b51289c/BVHLexer.py#L106), [`BVHParser`](https://github.com/endersaka/bvh-reader-2/blob/1f9fc27b604e4df12575fdb3a88fdfea4b51289c/BVHParser.py#L49), [`BVHListener`](https://github.com/endersaka/bvh-reader-2/blob/1f9fc27b604e4df12575fdb3a88fdfea4b51289c/BVHListener.py#L9), and [`BVHVisitor`](https://github.com/endersaka/bvh-reader-2/blob/1f9fc27b604e4df12575fdb3a88fdfea4b51289c/BVHVisitor.py#L10). The latest two can be leveraged, by subclassing, to further elaborate the BVH data as I did in the [`BPYBVHVisitor`](https://github.com/endersaka/bvh-reader-2/blob/1f9fc27b604e4df12575fdb3a88fdfea4b51289c/blender/script/BPYBVHVisitor.py#L28).

`BPYBVHVisitor` outputs the BVH data sections as a Python dictionary that, if dumped to a file (with `json.dumps()`) presents a structure like the [`tree.json`](https://github.com/endersaka/bvh-reader-2/blob/1f9fc27b604e4df12575fdb3a88fdfea4b51289c/tree.json) file.

`MOTION` frames are stored in `motion_data` property, as a `List` of `List`s (or `Array` of `Array`s, in JSON/JavaScript jargon). Each element of `motion_data` is a `List` containing one `Dict` for each bone.
**The fundamental difference with the RAW BVH format is that they are named!**

```JSON
"motion_data": [
    [
        {
            "name": "root",
            "Xposition": 2e-06,
            "Yposition": 1.674489,
            "Zposition": -8.356668,
            "Xrotation": -53.132072,
            "Yrotation": 3e-06,
            "Zrotation": -9e-06
        },
        {
            "name": "spine05",
            "Xposition": -0.0,
            "Yposition": -0.944275,
            "Zposition": 0.116946,
            "Xrotation": -7e-06,
            "Yrotation": -0.0,
            "Zrotation": -0.0
        },
        // Other elements...
    ]
    // Other frames...
]
```


Not only, also transform components are named using exactly the same convention as `CHANNELS` section. I designed it that way to facilitate the access to each frame-bone information.


## What's next?

At this point `blender/script/goofy_importer.py` showcases a series of utility functions that need to be adjusted, carefully tailored, and promoted to an API.

`pose_bones()` is the most relevant function for consuming by the MPFB Extension. `pose_bones()` must be capable to apply the first frame transformations stored in the BVH file (the only one frame at all, stored in the BVH files found in the MakeHuman [Asset Packs](https://static.makehumancommunity.org/assets/assetpacks.html)) to a target Blender armature (for example the _"Default"_ MPFB armature) as a its new pose, which is, essentially a Blender action with one keyframe.

`pose_bones()` does not implement yet the following ones:

1. Apply the pose to a target armature (it creates a new one, based on the BVH `HIERARCHY` section, which in turn is the _"Default"_ MPFB armature).
2. Store the bones positions as a Blender action with one keyframe.

I believe that the target armature (for accessing rest pose data) can be accessed in this way (which should be available in any mode).

```python
# 'Human.rig' is the commonly name of MPFB default rig.
armature_data = bpy.data.armatures['Human.rig']

# or
armature_data = bpy.data.armatures.get('Human.rig')
```


The second snippet (even if unusual in Blender community) is exception free: like the `Dict` equivalent method, `bpy.types.bpy_prop_collection.get()` returns `None` if no element with that name is found.

Once we got the armature data (an instance of [`Armature`](https://docs.blender.org/api/4.2/bpy.types.Armature.html) class) we can access its properties `bones` or `edit_bones` to retrive rest pose data.

Naturally, [line 305](https://github.com/endersaka/bvh-reader-2/blob/1f9fc27b604e4df12575fdb3a88fdfea4b51289c/blender/script/goofy_importer.py#L305),

```python
bone_rest_pose_data = next((b for b in REST_POSE if b.get('name') == segment_name), None)
```


will change to something like:

```python
bone_rest_pose_data = armature_data.bones.get(segment_name)
```


And the following lines ([307](https://github.com/endersaka/bvh-reader-2/blob/1f9fc27b604e4df12575fdb3a88fdfea4b51289c/blender/script/goofy_importer.py#L307) and [308](https://github.com/endersaka/bvh-reader-2/blob/1f9fc27b604e4df12575fdb3a88fdfea4b51289c/blender/script/goofy_importer.py#L308)) will have to change accordingly.

Read also [this annotation](https://github.com/endersaka/bvh-reader-2/blob/9c14fbc9556decee680ad9ac8d5e588ffee1ed1e/.vscode/linenote/blender/script/goofy_importer.py%23L303.md).


## [get_pose_bone_by_name()](https://github.com/endersaka/bvh-reader-2/blob/1f9fc27b604e4df12575fdb3a88fdfea4b51289c/blender/script/goofy_importer.py#L281)

This is the only dependency of `pose_bones()`, apart from `REST_POSE`. And I think it can be perfectioned as I mentioned above, by getting the armature first and then all the rest, with checks in the middle.


## Useful Information

While it is possible to find (given time and patience) all the required information inside the official BPY API documentation, such information is scattered among different documents. A central guide on how to work with bones is missing (as far as I know).
Therefore, I decided to write it down here, for my convenience and the convenience of eventual contributors in the future.


### Accessing Bones

Bone information is held withing the data structure of three different types, the classes [`bpy.types.Bone`](https://docs.blender.org/api/4.2/bpy.types.Bone.html#bpy.types.Bone), [`bpy.types.EditBone`](https://docs.blender.org/api/4.2/bpy.types.EditBone.html#bpy.types.EditBone), and [`bpy.types.PoseBone`](https://docs.blender.org/api/4.2/bpy.types.PoseBone.html#bpy.types.PoseBone).

If an armature is **selected** or **active**, it is possible to access it quickly, using [`bpy.context.object`](https://docs.blender.org/api/4.2/bpy.context.html#bpy.context.object) or [`bpy.context.active_object`](https://docs.blender.org/api/4.2/bpy.context.html#view3d-context).

```python
armature_object = bpy.context.object

#or
armature_object = bpy.context.active_object
```


When we access [`bpy.context.object.data`](https://docs.blender.org/api/4.2/bpy.types.Object.html#bpy.types.Object.data), the actual type of the property depends on the type of object selected in the scene. So, since, in our case the armature is the selected object, the class of `bpy.context.object.data` is [`bpy.types.Aramature`](https://docs.blender.org/api/4.2/bpy.types.Armature.html#bpy.types.Armature).

```python
# Instance of `bpy.types.Armature`
armature_data = armature_object.data
```


`bpy.types.Aramature` exposes two properties that give access to different types of bones data: [`bpy.types.Armature.bones`](https://docs.blender.org/api/4.2/bpy.types.Armature.html#bpy.types.Armature.bones) and [`bpy.types.Armature.edit_bones`](https://docs.blender.org/api/4.2/bpy.types.Armature.html#bpy.types.Armature.edit_bones).

To access them we have to be in the correct [object interaction mode](https://docs.blender.org/api/4.2/bpy_types_enum_items/object_mode_items.html#rna-enum-object-mode-items) among: `OBJECT`, `EDIT`, or `POSE`.

In fact, as explained in [Gotchas - Edit Bones](https://docs.blender.org/api/4.2/info_gotcha.html#edit-bones), `bpy.context.object.data.edit_bones` returns a collection of type [`ArmatureEditBones`](https://docs.blender.org/api/4.2/bpy.types.ArmatureEditBones.html#bpy.types.ArmatureEditBones), and to access it _"you must set the armature mode to Edit-Mode first (edit bones do not exist in Object or Pose-Mode)"_.

Similarly, `bpy.context.object.data.bones` _"live in Object-Mode"_.

```python
# Access edit bones for reading and writing
armature_object.mode_set('EDIT')

edit_bones = armature_data.edit_bones
```


> And I presume that `bpy.context.object.pose.bones` can be accessed _"in Object or Pose-Mode"_, since they say so. Though, it's not clear if they are programmatically "posable" in Object-Mode, but I assume that they are not.

To access pose bones, the call path it's slightly different: [`bpy.context.object.pose`](https://docs.blender.org/api/4.2/bpy.types.Object.html#bpy.types.Object.pose), which returns an instance of class [`bpy.types.Pose`](https://docs.blender.org/api/4.2/bpy.types.Pose.html#bpy.types.Pose), which in turn exposes the property [`bpy.types.Pose.bones`](https://docs.blender.org/api/4.2/bpy.types.Pose.html#bpy.types.Pose.bones) (note that this collection does not have its own specialized class, it is just an instance of [`bpy.types.bpy_prop_collection`](https://docs.blender.org/api/4.2/bpy.types.bpy_prop_collection.html#bpy.types.bpy_prop_collection)).

```python
# Access pose bones for reading and writing
armature_object.mode_set('POSE')

armature_pose = armature_object.pose
pose_bones = armature_pose.bones
```


> There is a particular aspect of Blender BPY documentation and examples that makes me think. Why don't they use [`bpy.context.armature`](https://docs.blender.org/api/4.2/bpy.context.html#bpy.context.armature) in place of [`bpy.context.object`](https://docs.blender.org/api/4.2/bpy.context.html#bpy.context.object)? There is also [`bpy.context.active_object`](https://docs.blender.org/api/4.2/bpy.context.html#bpy.context.active_object), but this, instead of helping me, is raising a lot of questions.


## How to Store the Pose

At the moment I am applying the pose transforms directly to the pose bones, but soon I will have to change it, so that it follows one of the methods described here [Animation](https://docs.blender.org/api/4.2/info_quickstart.html#animation), possibly the second one, since it allows to eventually store more than one frame quickly.