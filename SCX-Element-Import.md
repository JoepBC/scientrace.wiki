The `Import` Element is comparable to the [[Replace|SCX-Element Replace]] Element. This table presents a list of the main similarities and differences:

| Feature | Import Element | Replace Element |
|---|:-:|:-:|
| Assign data to a variable: | Yes | Yes |
| Assign local `Replace` variables: | Yes | No |
| Assign local `For-Key-From-To` variable loops: | Yes | No |
| Define via `<Value>` sub-element: | Yes | Yes |
| Define via `Value="x"` attribute: | No | Yes |
| Define via `File="x.xml"` attribute: | Yes | No |

### Example
```
    <Import Key="TILES">
        <For Key="TRANSLATE_X" From="0" To="8" Step="1" />
        <For Key="TRANSLATE_Y" From="0" To="16" Step="1" />
        <Value>
            <Rectangle Material="black" SideLength="10" Tag="tile_@TRANSLATE_X@x@TRANSLATE_Y@" Register="no">
                <Center xyz="0;0;0">
                    <Translate xyz="10;0;0" Factor="@TRANSLATE_X@" />
                    <Translate xyz="0;10;0" Factor="@TRANSLATE_Y@" />
                </Center>
                <Normal xyz="0;0;1" />
                <OrthogonalDirection xyz="0;1;0" />
            </Rectangle>
        </Value>
    </Import>
```

In the source, the "imported" value from the example can be inserted by referring to `@TILES@`, after the `Key` value (enclosed by `@` symbols) of the Import element.