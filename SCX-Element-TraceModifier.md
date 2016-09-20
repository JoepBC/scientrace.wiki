# Example RandomRing UniformAngles
```
<TraceModifier DistributionPattern="PeriodicRing" 
  SpatialDistribution="UniformAngles" AddSelf="no" 
  Random="no" ModifyCount="1">
    <MaxAngle Degrees="0.5" />
</TraceModifier>
```

# Example ProjectedSpiralGrid UniformProjections
```
<TraceModifier DistributionPattern="ProjectedSpiralGrid" SpatialDistribution="UniformProjections" 
  AddSelf="no" RandomSeed="-1" ModifyCount="16">
  <MaxAngle Degrees="45" />
</TraceModifier>
```

##### Help on the parameters
_For help on the `DistributionPattern` and `SpatialDistribution` see below this section._
* **RandomSeed:** An {[[Integer|SCX-Type Integer]]} value. Set to "-1" to have unseeded random. Any other value should reproduce the same random values upon reperforming the simulation. 
* **ModifyCount:** An {[[Integer|SCX-Type Integer]]} value. When added to a [[LightSource|SCX Element LightSource]] a single ray can be transformed into many new. The `ModifyCount` parameter defined the amount of rays.
* **AddSelf:** A {[[Boolean|SCX-Type Boolean]]} value that tells whether the original beam should be included in the set of created rays for a LightSource (see also `ModifyCount`). 
* **Random:** A {[[Boolean|SCX-Type Boolean]]} value. Some Modifiers are periodic (e.g. `ProjectedSpiralGrid`, `SquareGrid` and `PeriodicRing`) and can be parsed as such when the `Random` attribute is set "false".
* **MaxAngle:** An [[Angle|SCX Element Angle]] element that defines the (maximum) angle to which the trace is modified.

# About

TraceModifiers are THE CRUCIAL element that allows for managing the divergence of light sources. It can modify the direction of a ray, or simply duplicate it to an entire set of modified traces with modified orientations along a given distribution.

`TraceModifiers` may even be combined, by simply adding two or even more `TraceModifier` elements to a `LightSource` element, although in most cases this is probably not very useful.

Two terms that might need some explanation here are DistributionPattern and SpatialDistribution, which together define the actual distribution of modified traces.

To describe this, it helps to look at a trace as a line with a starting location and a direction. When modifying this trace, the location remains the same, but the direction is modified according to the description.

### SpatialDistribution and DistributionPattern
Imagine the direction vector mentioned earlier. Imagine this vector directing towards the normal of a flat surface. Now say we want to modify this trace to have a max angle of 30 degrees. Using a pair of compasses, we can draw a line on the flat surface at 30 degrees of the original trace. If we want the modified traces to occur with a equal chance on any location on this surface, we could use the `RandomUniformDensityCircle` as `DistributionPattern` and `UniformProjections` as a `SpatialDistribution`.

In many cases though, we do not want to base the modifications on projections on a flat surface, but we want to distribute modifications based on angles. Now, instead of imagining the direction vector to point to a flat surface, imagine this vector to start at the center of a sphere. Again, using a pair of compasses, we are able to draw a circle on the sphere at an angle of 30 degrees. In order to obtain a uniform distribution of spots on the circle up to the given angle, we could use the `RandomUniformDensityCircle` as `DistributionPattern` and `UniformAngles` as a `SpatialDistribution`.

For the `DistributionPatterns` that contain the word `Ring`, the `SpatialDistribution` is irrelevant. For all others, particularly at larger angles, the given distributions differ.

Images to better understand the different `DistributionPatterns` and `SpatialDistribution` will be added later. //TODO

A better explanation on TraceModifiers will be written soon, but for now all `DistributionPatterns` and `SpatialDistribution`s options can be retrieved from the source code comments below.

### Distribution Patterns
(quick and dirty copy from source at 17:35, 20 July 2015 (CEST))
```
/// <summary>
/// The DistributionPattern describes the method via which points are distributed over
/// 2D surface.
/// </summary>
public enum DistributionPattern {
	// Not set
	Undefined = 0,
	// Divide the modifications via a square grid 
	SquareGrid = 1,
	// Divide modifications (seeded) randomly, but uniform on average, on a circle surface
	RandomUniformDensityCircle = 2,
	// Divide modifications (seeded) randomly on a circle surface, but with a distribution
	// density which is linear with the radius instead of the surface.
	RandomAngleRadiusCircle = 3,
	// Divide modifications along a "spiral distribution" for a 2D surface
	ProjectedSpiralGrid = 4,
	/*// Divide modifications along a "spiral distribution" for a 3D spheric surface
	//SphericalSpiralGrid = 5, <-- currently disabled */
	// Divide modifications periodically on (NOT within!) a circle (-> ring) with a fixed number of nodes
	PeriodicRing = 6,
	// Divide modifications randomly on (NOT within!) a circle with a fixed ratio
	RandomRing = 7
	}
```

### SpatialDistributions
(quick and dirty copy from source at 17:35, 20 July 2015 (CEST))
```
/// <summary>
/// A distribution on a 2D surface (creaded by a DistributionPattern) can be translated 
/// to spatial vectors using different methods described by the SpatialDistribution flags.
/// </summary>
public enum SpatialDistribution {
	Undefined = 0,
	// Uniform angles (which means that equal distances between points translate to
	// equal distances between angles) distribute the 2D pattern on a spherical surface 
	// range (-1:1, -1:1) using vectors with equal radii. 
	// A rough example is drawn below:
	//     _
	//    /|\
	//   (\|/)
	UniformAngles = 1,
	// Uniform projections simply translates the 2D pattern to a pattern described by two
	// (3D base) vectors on a given distance from the origin.
	//   _____
	//   \ | /
	//    \|/ 
	UniformProjections = 2
	}
```