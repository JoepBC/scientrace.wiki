The PreProcess part defines variables used by Scientrace XML. A variable with name X can be inserted anywhere (as long as the created XML remains valid) by `@X@`. Note that for improved readability variables are written in FULL CAPS, although alterations (case sensitive) are technically possible.

# Example
```
<PreProcess>
	<Replace Key="TILE_ROWS" Value="4" Tag="number of vertical tiles - 1, as starting at tile 0" />
	<Replace Key="TILE_COLUMNS" Value=10" />
	<Replace Key="SOLAR_CELL_SIDE_LENGTH" Value="0.2" />
	<Replace Key="AZIMUTH_DEGREES" Value="30" />
	<Replace Key="ELEVATION_DEGREES" Value="45" />

	<Replace Key="FIELD_OF_VIEW" Value="30" />

	<Import Key="TILES">
		<For Key="TRANSLATE_X" From="0" To="@TILE_COLUMNS@" Step="1" />
		<For Key="TRANSLATE_Y" From="0" To="@TILE_ROWS@" Step="1" />
		<Value>
			<SquareCell Material="black" SideLength="@SOLAR_CELL_SIDE_LENGTH@" Tag="tile_@TRANSLATE_X@x@TRANSLATE_Y@">
				<Center xyz="0;0;0">
					<Translate xyz="@SOLAR_CELL_SIDE_LENGTH@;0;0" Factor="@TRANSLATE_X@" />
					<Translate xyz="0;@SOLAR_CELL_SIDE_LENGTH@;0" Factor="@TRANSLATE_Y@" />
				</Center>
				<Normal xyz="0;0;1">
					<Rotate>
						<AboutAxis xyz="-1;0;0" />
						<Angle Degrees="@ELEVATION_DEGREES@" />
					</Rotate>
					<Rotate>
						<AboutAxis xyz="0;1;0" />
						<Angle Degrees="@AZIMUTH_DEGREES@" />
					</Rotate>
				</Normal>
				<OrthogonalDirection xyz="0;1;0" />
				<Register SolarCell="no" />
			</SquareCell>
		</Value>
	</Import>

</PreProcess>
```
## Replace
* `Replace`: A {[[SCX-Type KeyValue]]} pair. Has a `Key` and a `Value` attribute, defining `Value` to the variable named after the value of `Key` enclosed by `@` signs. This may happen recursively: the new value may also include variables.

## Import
* `Import`: 
The variable is replaced by the contents of a file or a `Value` element. In case of a file (by defining the filename in the `File` attribute), the path may be relative to the working path, or an absolute value to the file. For portability purposes it is strongly advised to use relative paths as much as possible, and separate folders with a forward-slash instead of a backslash. The `Import` values can be modified by `local variables`, even `for loops`. In case of a `for loop`, the results for all values will be put after each other within the same variable (defined by the `Key` attribute of the `Import` element). Again, variables can be used by inserting `@Key` in the XML source. E.g., the `Import` value in the example above can be inserted by using `@TILES@`.