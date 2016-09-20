The whole environment is built on user supplied 3D vectors. In addition to static vectors, Scientrace XML allows operations upon static vectors, allowing for the more dynamically creation of simulation environment. Where a coherent setup is created upon a limited amount of parameters (lengths, rotation angles, rotation bases, translation vectors, or even base transformation matrices) instead of large sets of obscure vectors that make it dicult to tell their physical relevance.

Some examples of Vector operations below:
Attributes: "Multiply", "NewLength"

Operation element examples:
### Rotate
```
<Rotate>
  <Angle Radians="3.1416" />
  <AboutAxis xyz="1;0;0" />
</Rotate>
<Rotate>
  <Angle Degrees="180" />
  <AboutAxis xyz="1;0;0" />
  <AboutOrigin xyz="10;0;0" />
</Rotate>
```
The two examples illustrate two differences: angles can be specified using radians and degrees, where pi radians equals 180 degrees. Both Angle tags do (except for some decimal rounding on the pi in the Radians example) the same. 

The other difference is the use of "AboutOrigin". By default, a vector is rotated about an axis through the 0;0;0 vector. When the AboutOrigin element is included, the AboutAxis is set to go through this point instead.

### Translate
``` 
<Translate xyz="10;20;10" Factor="2"/>
```
Simply add a vector. The optional "Factor" attribute (default=1) will multiply the translation vector. In this example "20;40;20" is added.

### AverageWith
```
<AverageWith xyz="10;20;10" Factor="0.1">
```
The vector is averaged with a given factor, again the supplied vector is multiplied with the optional Factor attribute (default=1). In this example, the vector is averaged with a vector "1;2;1".

### Multiply
```
<Multiply x="1" y="10" z="4" Factor="2" />
```
Element-wise multiplication. Factor works as examples above. E.g., ```<Vector xyz="2;2;2"><Multiply x="1" y="10" z="4" Factor="2" /></Vector>``` will end up being "4;40;8".

### Formula
```
<Formula x="10*x*y" y="5" z="sqrt(10+z^2)" />
```
The x, y and z component of the vector can be used in the x, y and z attributes of the Formula tag to use in [[mXparser expressions]].