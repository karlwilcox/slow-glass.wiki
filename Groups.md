Groups can be used to carry out actions on a set of images at the same time. Groups are considered to be a type of resource so can be treated very much like a single image.

## Creating Groups

Groups are named and share the same namespace as image resources, so make sure that they are different. To create a group use the command:

```
Create group named <group-name>
```

You can then add any number of sprites to the group with the command:

```
Add to group <group-name> <sprite-name-1> <sprite-name-2> …
```

Note that adding a sprite to a group means that it will not appear until the group is placed somewhere using the **place** command. Hence it is usually a good idea to put group creation, sprite creation and the adding of those sprites to the group, and its placement all under the same trigger.

## Using Groups

The group can now be used exactly the same as any other image. It can be placed in scene using the **place** command, it can be re-sized, moved, have its transparency changed etc. and the commands will apply to every sprite within the scene.

It is still possible to control individual sprites within a group, just use the sprite name as normal (so do not give your group the same name as a sprite, I suggest using -group as a suffix on group names).

## The Size of the Group “Image”


