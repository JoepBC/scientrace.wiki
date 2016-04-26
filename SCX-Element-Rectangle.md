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
		<Width xyz="1;0;0" />
		<Height xyz="0;0;1" />
	</Rectangle>
```
Note that the Height/Width method does not specify a normal direction, which is relevant for 2D exports as the photon distribution plot (PDP, an SVG file) and the Histogram angles. The _front_ normal is defined by the _right hand rule_ when turning the `Width` vector to the `Height` vector.

Using the right hand rule is as follows: turn the fingers of your right hand in the direction of this rotation from `Width` to `Height`. Your stretched thumb will now point along the direction of the surface normal, so _into the front side direction_.