```
<CameraFrom xyz="1;0;0" />
```
A Location vector from where the viewer (in the 3D export) is observing the environment towards to 0;0;0 location vector. In case the center of the view should be different, the CameraViewpoint location vector can be added. Note that e.g. in the example of `CameraFrom xyz="1;0;0"`, in order to focus at e.g. `"0;0.2;0.4"`, the CameraViewpoint Element should become `<CameraViewpoint = "1;0.2;0.4" />`. 

```
<CameraViewpoint xyz="1;2;3" />
<CameraRotation>
  <Vector xyz="0;1;0" />
  <Angle Degrees="30" />
</CameraRotation>
```
The CameraViewpoint defines the location from where the viewer is observing the environment. The default location is `"0;0;1"`, looking into the `-Z` direction. To change this direction, use the `CameraRotation` element. E.g. to look along the `Z axis`, rotate `90 Degrees` along the `Y axis` (as opposed to the 30 degrees in the example).