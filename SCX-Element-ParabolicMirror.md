# Example with a nested border. 

*As a parabola has an infinite surface (and Scientrace does not know how to handle that) it has to be limited by a border.*

```
	<ParabolicMirror Material="mirror" DistanceToMirror="97.0E-3">
		<FocusPoint xyz="-76.35E-3;9.76E-3;-26.7E-3" />
		<MirrorAxis xyz="0;0;1" />
		<Border Class="CombinedBorder">
			<Border Class="CylindricalBorder" Radius="250E-3">
				<Location xyz="0;0;0" />
				<DirectionLength x="0" y="0" z="-144.7E-3" />
			</Border>
			<Border Class="BoxBorder">
				<Location x="0" y="0" z="0" />
				<Width x="0.250" y="0" z="0" />
				<Height x="0" y="0.250" z="0" />
				<Length x="0" y="0" z="-0.1671" />
			</Border>
		</Border>
	</ParabolicMirror>
```