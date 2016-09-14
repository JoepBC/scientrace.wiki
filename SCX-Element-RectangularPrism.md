# Example

```
<ScientraceConfig>
<ObjectEnvironment>
<RectangularPrism Material="air">
    <Location xyz="0;0;0" />
    <Width xyz="1;0;0" />
    <Height xyz="0;1;0" />
    <Length xyz="0;0;1" />
</RectangularPrism>
</ObjectEnvironment>
</ScientraceConfig>
```

Alternatively, instead of the ```Location``` element, the ```Center``` vector element is allowed. Instead of addressing a starting corner, the center of the cube (where all diagonals meet) is assigned.