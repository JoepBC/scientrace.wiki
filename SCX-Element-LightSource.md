Light sources are always created as a `LightSource` element with a given `Class`, which describes how the beams within the `LightSource` element are defined.

## Examples
### General attributes:
```
    <LightSource RayCount="100" MaxInteractions="40" MinIntensity="0.01" Distance="0.15" Intensity="1">
        <Spectrum Class="range" From="350" To="1800" ModuloMultiplier="313" /> 
        <!-- TraceModifier instances here -->
    </ LightSource>
```
In order to create diverging beams, e.g. point-sources or to simulate e.g. the angular aperture of sunlight (see &theta;<sub>s</sub> in https://en.wikipedia.org/wiki/File:Acceptance_Angle-Angular_Aperture_Of_Sunlight.png ), use [[TraceModifier|SCX-Element TraceModifier]] elements.

_**NOTE** the attributes above can be added any to the class definitions below. A light source always needs a class._
##### Help on the parameters
* **RayCount:** An {[[Integer|SCX-Type Integer]]} value. The amount of rays that are emitted from the light source
* **MaxInteractions:** An {[[Integer|SCX-Type Integer]]} value. Stop simulating this ray after this amount of interactions at surfaces. The lower this number, the faster the simulation, but the less accurate the outcome.
* **MinIntensity:** A {[[Float|SCX-Type Float]]} fraction (`0 <= x <= 1`). This is another method to increase simulation speeds. In relation to the original 
* **Spectrum:** A [[Spectrum|SCX Element Spectrum]] element (find more details on this on the Spectrum page).
* **Intensity:** A {[[Float|SCX-Type Float]]} value that defines the total intensity of traces emitted by the lightsource. When absent, the intensity wil vary with the number of traces, and as a function of the used spectrum. When the Intensity attribute is set, the sum of all traces will always have this intensity.

### Class: `RandomCircle`
```
	<LightSource Class="RandomCircle" Radius="10" RandomSeed="1" RayCount="100">
		<Location xyz="0;0.1;0" />	
		<Normal xyz="0;-1;0" />
		<Direction xyz="0;-1;0" />
	</LightSource>	
```
##### Help on the parameters
* **Diameter** or **Radius** (choose one)**:** A {[[Float|SCX-Type Float]]}. The spiral is constructed within a circle with this radius/diameter.
* **RandomSeed:** An {[[Integer|SCX-Type Integer]]} value to use the same 'random' values on repeating the simulations with this seed. 
* **Location:** A {[[Vector|SCX-Struct Vector]]}. The corner of the rectangle.
* **Normal:** A {[[NonzeroVector|SCX-Struct NonzeroVector]]}. The normal of the plane within which the circle is created.
* **Direction:** A {[[NonzeroVector|SCX-Struct NonzeroVector]]}. The direction of the beams leaving the rectangle.

### Class: `RandomRectangle`
```
<LightSource Class="RandomRectangle" RandomSeed="1"  RayCount="100">
		<Location xyz="0;0;0" />
		<Width xyz="1;0;0" />
		<Height xyz="0;1;0" />
		<Direction x="0" y="0" z="-1" />
	</LightSource>
```
##### Help on the parameters
* **RandomSeed:** An {[[Integer|SCX-Type Integer]]} value to use the same 'random' values on repeating the simulations with this seed. 
* **Location:** A {[[Vector|SCX-Struct Vector]]}. The corner of the rectangle.
* **Width:** A {[[Vector|SCX-Struct Vector]]}. The Width vector of the rectangle.
* **Height:** A {[[Vector|SCX-Struct Vector]]}. The Height vector of the rectangle.
* **Direction:** A {[[NonzeroVector|SCX-Struct NonzeroVector]]}. The direction of the beams leaving the rectangle.

### Class: `Spiral`
The Spiral light source might sound a bit strange, but think of it, an Archimedean spiral is one of the best way to equally non-randomly distribute points in a circle. When the number of loops (attribute `Loops`) is not supplied manually, a custom method is used to calculate a number of loops that should cause a distance in between the loops that makes the distance in between points on a single track on average equal to the distance of point on neighbouring tracks (loops).
```
<LightSource Class="Spiral" Loops="3" Diameter="1.5E-2" RayCount="100">	
		<Location xyz="0;0;0" />
		<SpiralAxis xyz="0;0;-1" />
		<Direction x="0" y="0" z="-1" />
</LightSource>
```
##### Help on the parameters
* **Loops:**: A {[[Float|SCX-Type Float]]}. The number of loops/tracks within the spiral, starting at the center onto the last ray on the spiral.
* **Diameter** or **Radius** (choose one)**:** A {[[Float|SCX-Type Float]]}. The spiral is constructed within a circle with this radius/diameter.
* **SpiralAxis:** A {[[NonzeroVector|SCX-Struct NonzeroVector]]}. The normal to the plane in which the spiral is created.
* **Location:** A {[[Vector|SCX-Struct Vector]]}. The center of the spiral.
* **Direction:** A {[[NonzeroVector|SCX-Struct NonzeroVector]]}. The direction of the beams leaving the spiral. This is not necessarily equal to the SpiralAxis.


### Class: `CustomTraces`
Simply define a set of traces to emit. One Trace element for a single ray of light.

```
<LightSource Class="CustomTraces" MaxInteractions="40" MinIntensity="0.001" Tag="custom_lightsource" RayCount="10">
<Trace m="5E-07" Intensity="1" Tag="#942070197">
    <Location x="8.0741618641531865" y="201.42209223770635" z="49.001270189221941" />
    <Direction x="0.5" y="0" z="-0.86602540378443871" />
  </Trace>
  <Trace m="5E-07" Intensity="1" Tag="#154176603">
    <Location x="-0.52225883678637786" y="203.12687922181883" z="49.001270189221941" />
    <Direction x="0.5" y="0" z="-0.86602540378443871" />
  </Trace>
  <Trace nm="500" Intensity="1" Tag="#739212823">
    <Location x="22.334651224703837" y="204.64186914015647" z="49.001270189221941" />
    <Direction x="0.5" y="0" z="-0.86602540378443871" />
  </Trace>
</LightSource>
```
##### Help on the parameters of the Trace elements
* **Location:** A {[[Vector|SCX-Struct Vector]]}. The start of the trace.
* **Direction:** A {[[NonzeroVector|SCX-Struct NonzeroVector]]}. The direction the trace propagates from its starting location.
* **Intensity:**: A {[[Float|SCX-Type Float]]}. The intensity of the trace. By specifying different intensity's for different traces, their relative contribution to the entire light source can be varied.
* **nm** or **m** (choose one)**:** A {[[Float|SCX-Type Float]]}. The wavelength of the trace given in resp. nanometers or meters. Exponential notations are permitted, e.g. 600E-9 equals 600*10^-9. The statements `m="600E-9"` and `nm="600"` are interchangeable and result in the same thing.
