# LensPlanoCenter example:
The ``LensPlanoCenter`` element locates the center of the flat side of the ring. When MinAngle>0, this location is inside the ring (when MinAngle==0, there is no ring, just a lens).
```
<ScientraceConfig><ObjectEnvironment>

<FresnelLensRing LensSphereRadius="1" Material="bk7">
    <LensPlanoCenter xyz="0;0;1" />
    <MinAngle Degrees="10" />
    <MaxAngle Degrees="20" />
    <OpticalAxis xyz="0;0;1" />
</FresnelLensRing>

</ObjectEnvironment></ScientraceConfig>
```

# LensSphereCenter example:
The ``LensSphereCenter`` element locates the center of the sphere on which the ring shape is based. This center is normally outside the lens ring.
```
<ScientraceConfig><ObjectEnvironment>

<FresnelLensRing LensSphereRadius="1" Material="pmma">
    <LensSphereCenter xyz="0;0;1" />
    <MinAngle Degrees="10" />
    <MaxAngle Degrees="20" />
    <OpticalAxis xyz="0;0;1" />
</FresnelLensRing>

</ObjectEnvironment></ScientraceConfig>
```