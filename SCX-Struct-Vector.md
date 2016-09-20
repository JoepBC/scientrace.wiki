A 3D vector struct.

### Example: separate x, y and z separately.
An example for a Vector called `VectorName`, which should of course be the name of the Element for which the struct is used. Typical names are `Location`, `Width`, `Normal`, etc.
```
<VectorName x="1" y="2" z="3" />
```

* **x**, **y**, **z:** {[[Float|SCX-Type Float]]} values for the resp. x, y and z component of the vector. Note the lowercase, whereas most attributes in `Scientrace` start with an uppercase.

### Example: single/short string input
```
<VectorName xyz="1;2;3" />
```
* **xyz:** A {[[String|SCX-Type String]]} containing the x, y and z vector elements ([[Float|SCX-Type Float]]'s) in that order, separated with semicolons (`;`).

### See also
* [[SCX-Struct NonzeroVector]]
* [[Vector Operations]]