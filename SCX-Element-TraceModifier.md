# Example
```
<TraceModifier DistributionPattern="RandomRing" 
  SpatialDistribution="UniformAngles" AddSelf="no" 
  RandomSeed="-1" ModifyCount="1">
    <MaxAngle Degrees="0.5" />
</TraceModifier>
```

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
