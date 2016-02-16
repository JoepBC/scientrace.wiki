
```
<CircularFresnelPrism Material="pmma" TeethCount="16">

<LongSideAngle Degrees="30" />
<ShortSideAngle Degrees="89" />

<Location xyz="0;0;0.10" />
<SurfaceVector1 xyz="0;1.2;0" />
<SurfaceVector2 xyz="1.2;0;0" />

</CircularFresnelPrism>
```


### Example in full setup

The following code will produce the prisms as shown in the image:
```
<?xml version="1.0" encoding="utf-8"?>
<!-- Author: Joep Bos-Coenraad, jbos@scientrace.org -->
<ScientraceConfig ConfigID="@CONFIGKEY@" ConfigDescription="@CONFIG_DESCRIPTION@">

<!-- Place your objects here -->
<ObjectEnvironment Environment="air" Radius="1.5" DrawAxes="yes" MinIntensity="0.001" Tag="">

<!-- Change the 3D viewpoint here -->
<CameraViewpoint x="0" y="0" z="5" />

<!-- The Fresnel prism as described above. 
Note that ovale prisms are also possible when the lengths
 of SurfaceVector1 and SurfaceVector2 are different. -->
<CircularFresnelPrism Material="pmma" TeethCount="16">
	<LongSideAngle Degrees="30" />
	<ShortSideAngle Degrees="89" />
	<Location xyz="0;0;0.10" />
	<SurfaceVector1 xyz="0;1.2;0" />
	<SurfaceVector2 xyz="1.2;0;0" />
</CircularFresnelPrism>


</ObjectEnvironment>
</ScientraceConfig>
```

#### Top view 3D still (as defined by the CameraViewpoint)
* Note that as `<SurfaceVector1 xyz="0;1.2;0" />` and `<SurfaceVector2 xyz="1.2;0;0" />`, the prism "slope" is in the `x*SurfaceVector1 + y*Height` plane (Height is by default the cross product of SurfaceVector1 and SurfaceVector2). This causes the lines that separate the _teeth_ to be parallel to `SurfaceVector2`.
![Image of the Circular Fresnel prism from the top](https://raw.githubusercontent.com/JoepBC/scientrace/gh-pages/images/c_circular_fresnel_top.png)

#### Side view 3D still (the original viewpoint was rotated)
![Image of the Circular Fresnel prism from the side](https://raw.githubusercontent.com/JoepBC/scientrace/gh-pages/images/c_circular_fresnel_side.png)