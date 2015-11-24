`Angles` may be given in `Radians` or `Degrees`. Therefore a struct element has been introduced.

Both examples below do exactly the same thing. Both the `Radians` and the `Degrees` attributes are {[[Float|SCX-Type Float]]}s. AngleName is just a placeholder for the actual variable name used by an [[SCX-Element|Scientrace-XML-Elements]].

### Example submitting degrees
```
<AngleName Degrees="45" />
```

### Example submitting radians
```
<AngleName Radians="0.785398163" />
```
* explanation: pi / 4 = 0.785398163 is the same as 90 degrees