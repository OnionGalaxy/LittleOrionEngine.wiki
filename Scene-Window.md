![](https://github.com/Unnamed-Company/LittleOrionEngine/blob/master/Media/Wiki/wiki-scene_window.png)

*The default Scene Window.*

The Scene Window contains an interactive view of the [Scene](https://github.com/Unnamed-Company/LittleOrionEngine/wiki/Scene-Management) that you are creating. Here you will be able to select and modify [GameObjects](https://github.com/Unnamed-Company/LittleOrionEngine/wiki/GameObjects).

## Navigating through Scene Window
### Scene Window navigation controlls
- To select a GameObject `LClick` on it.
- To enable camera movement hold `RClick` inside the Scene Window.
- Move mouse to look around.
- Press `W` `A` `S` `D` to move camera around.
- Press `Q`/`E` to increase/decrease camera height.
- Use the mouse wheel to zoom in/out.
- Hold `LShift`to duplicate camera movement speed.
- Press `F` to focus in the selected GameObject.
- You can also `DoubleLClick` on a GameObject to focus it.
- With movement disabled, press `LAlt` + `LClick` to orbit around selected GameObject.

### Scene camera Gizmo
Other possible way to modify Scene camera is using the Scene camera Gizmo. It is represented as a multicolored cube at the right top corner of Scene Window. To manipulate the angle of the camera, just drag the cube around. You can also align the camera with an axis by clicking on one of the sides of the cube.

![](https://github.com/Unnamed-Company/LittleOrionEngine/blob/master/Media/Wiki/wiki-scene_window_camera_gizmo.png)

*Scene camera Gizmo* 

## Transforming GameObjects
The engine offers the possibility to edit GameObjects [geometric transformations](https://github.com/Unnamed-Company/LittleOrionEngine/wiki/Transform) with Gizmos. With them you can edit the translation, rotation and scale of a GameObject. To do so select a GameObject, and a Gizmo will appear on it. Then you can use your mouse to interact with the current Gizmo. The default Gizmo is translation, but it is possible to change the Gizmo type using the controls on the [Toolbar](https://github.com/Unnamed-Company/LittleOrionEngine/wiki/Toolbar).

![](https://github.com/Unnamed-Company/LittleOrionEngine/blob/master/Media/Wiki/wiki-scene_gizmo_controls.png)

*Translation Gizmo* 

## Creating GameObjects
Is possible to create a GameObject from an imported Asset just dropping the desired `.fbx` file from the [Project Window](https://github.com/Unnamed-Company/LittleOrionEngine/wiki/Project-Window). A new GameObject will be created as a child of the Scene root, and it will have one child for each mesh saved in the `.fbx` file.
