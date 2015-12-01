# Example: WidthRings
15 rings with equal width and same base sphere
```
    <FresnelLens DoubleConvex="no" FocusWavelength="500E-9" WidthRings="15" Radius="1">
        <LensPlanoCenter xyz="0;16;0" />
        <FocalVector xyz="0;-16;0" />
        <Material Class="StaticNTransparant" RefractiveIndex="1.5" Reflects="true" />
    </FresnelLens>
```

# Example: VarRings
15 rings with equal width, but with varying radii in order to approach a perfect aspherical lens
```
    <FresnelLens DoubleConvex="no" FocusWavelength="500E-9" VarRings="15" Radius="1">
        <LensPlanoCenter xyz="0;16;0" />
        <FocalVector xyz="0;-16;0" />
        <Material Class="StaticNTransparant" RefractiveIndex="1.5" Reflects="true" />
    </FresnelLens>
```