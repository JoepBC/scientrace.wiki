The X3D export can be viewed from any direction. An viewer will probably allow the user to change the orientation along which the 3D file is viewed. Nevertheless it can be useful to start looking at your environment from a comfortable orientation. When scripts are used to convert X3D files to bitmaps, for example in order to make a 3D movie out of a batch, it is necessary to properly define the default viewpoint using the elements described below.

The default direction of the camera is (0;0;-1). Starting at the positive side of Z axis, having the Y axis up, the X axis to the right.

# Example: `CameraViewpoint` and `CameraRotation`
```
    <!-- Change the 3D viewpoint here -->
    <CameraViewpoint xyz="-10;5;10" /> 
    <CameraRotation>
        <Vector xyz="0;1;0" />
        <Angle Degrees="-20" />
    </CameraRotation>
```
* `CameraViewpoint` defines the location in space where the camera stands.
* `CameraRotation` contains a vector and an angle. The default camera direction (by default it views parallel to/along the z-axis, see above), is rotated with `Angle` along `Vector`.

# Example `CameraFrom`
```
    <CameraFrom xyz="-1;0;0" />
```
* `CameraFrom`: this will set the viewpoint to the `CameraFrom` value, but also rotate the camera such that it views the environment's origin (0;0;0) from here.

# Combining both:
```
    <CameraFrom xyz="@CAM_DIR@" />
    <CameraViewpoint xyz="@CAM_DIR@"> 
        <Translate y="6" />
    </CameraViewpoint>
```
When combining `CameraFrom` with `CameraViewpoint` or `CameraRotation`, the CameraFrom values are overwritten by the latter. This can be usefull if you want to orient your camera along a given direction (which should than be the negative value set to `CameraFrom`), but aim at a location different from the environment's origin, by setting the `CameraViewpoint` to a location where the aimed center is centered by adding this new center location to the `CameraFrom` vector (see example above, where `6` is added to the CameraFrom `y` value, both set by a variable in the [[PreProcess|SCX Element PreProcess]] section).