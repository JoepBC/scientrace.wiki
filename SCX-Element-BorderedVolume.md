# Example

```
<BorderedVolume>
	<Material Class="StaticNTransparent" RefractiveIndex="1.75" Reflects="True" />
	<SubVolume Tag="a grid finger">
		<Plane Tag="Base">
			<Location xyz="0;0;1" />
			<AllowedNormal xyz="0;0;-1" />
		</Plane>
		<Plane Tag="Base">
			<Loc1 xyz="0;0;0" />
			<Loc2 xyz="0;1;0" />
			<Loc3 xyz="0;0;1" />
			<IncludeLoc xyz="1;1;1" />
		</Plane>
	</SubVolume>
</BorderedVolume>
```