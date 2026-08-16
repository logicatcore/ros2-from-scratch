# Commands used

To generate a TF-tree
```bash
ros2 run tf2_tools view_frames
```

Visualizing URDF in RViz
```bash
ros2 launch urdf_tutorial display.launch.py model:=/workspaces/ros2-from-scratch/module11/box_robot.urdf
```
or
```bash
ros2 launch urdf_tutorial display.launch.py model:=$(pwd)/module11/box_robot.urdf
```

# Links

* A complete list of links can be found here: https://wiki.ros.org/urdf/XML/joint
* Some common link types are
  * Fixed: As previously mentioned, this is if you have two parts that are not moving
  * Revolute: A rotation with a minimum and maximum angle, for example, in robotic arms
  * Continuous: An infinite rotation, usually used for wheels
  * Prismatic: If you need to make a part of your robot slide (only translation, no rotation)
  
# The process to add a new link to your URDF:

1. Add a new <link> tag and set all origin elements to 0.
2. Add a new <joint> tag. You have to specify a parent and child link. The parent link will be an existing link you've already created, and the child link is the new link you've just added. Set all origin elements to 0.
3. Fix the origin of the joint. Visualize the URDF in RViz, disable the visual for the new link, and figure out where the frame for the new link should be relative to its parent.
4. If the joint is associated with a movement, set the joint type. Depending on the type, you might have to set the axis of rotation/translation, some limits, and so on.
5. Once the frame origin is correct, enable the visual in RViz and fix the visual origin for the link (only for the child link, not the parent link).

## A few important things to remember are as follows:
* Only add one link and one joint at a time. Finish the process, then add another link.
* Don't modify the origin of the parent link or any link you've already created before. This is a sure way to start messing up with the URDF and spending hours on debugging. If you need to go back to a previous link, then disable all children, fix the link, and continue from there.
* One link can have several children, but only one parent.
* After each modification, as small as it can be, always verify in RViz. Don't try to modify several origin elements at the same time. Change one, validate it, then go to the next one.
* You can verify that the relationship between all links is correct by printing the TF tree.