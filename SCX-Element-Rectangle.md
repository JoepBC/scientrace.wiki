The Rectangle is a 2D (flat, it has no volume) surface which can be used for mirrors and absorbers, but is also the element to be used as _projection screen_ or _solar cell_. For the latter uses, include the `Register="true"` as suggested below. By doing so, it allows the Rectangle object to export images and statistics.

## Examples
### SideLength/PointingTowards method:
##### Using PointingTowards:
```
	<Rectangle Material="black" SideLength="1" Tag="solar cell" Register="true">
		<Center xyz="0;0;0" />
		<PointingTowards xyz="0;0;1" />
		<OrthogonalDirection xyz="1;0;0" />
	</Rectangle>
```

##### Using normal element:
```
	<Rectangle Material="black" SideLength="1" Tag="solar cell" Register="true">
		<Center xyz="0;0;0" />
		<Normal xyz="0;0;1" />
		<OrthogonalDirection xyz="1;0;0" />
	</Rectangle>
```

##### Height/Width method:
```
	<Rectangle Material="black" Tag="solar cell" Register="true">
		<Location xyz="0;0;0" />
		<Height xyz="0;0;1" />
		<Width xyz="1;0;0" />
	</Rectangle>
```
