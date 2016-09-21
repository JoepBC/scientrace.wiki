# PlanoConvexLens example

```
<ScientraceConfig><ObjectEnvironment>

<PlanoConvexLens LensDiameter="2" Material="bk7">
  <PlanoCenter xyz="0;0;0" />
  <SphereRadius xyz="1;0;0" />
</PlanoConvexLens>

</ScientraceConfig></ObjectEnvironment>
```

Note: the PlanoConvexLens has a definition which is based on geometry rather than optics (use the lensmaker formula to calculate the sphere radius for a lens with a given refractive index and focal distance. The [[SCX-Element DoubleConvexLens]] and [[SCX-Element FresnelLens]] allow easier creation of lenses given focal distance e.g.