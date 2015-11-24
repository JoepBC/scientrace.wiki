### Example
Below are the values for the different output elements and their default values.
```
<Output Path="out">
    <X3D Filename="3dview_%o_@READABLE_CONFIGKEY@.x3d" Export="true" />
    <YieldData Filename="data_@BATCH_ID@_%o" 
        HTMLWriteMode="append" ExportHTML="true" 
        ExportCSV="true" CVSWriteMode="append" />
    <Histogram Export="yes" Filename="histogram_@BATCH_ID@_%o.csv" Resolution="1.0" />
    <SVG Filename="pdp_%o_@READABLE_CONFIGKEY@.svg" Export="yes" Grid="true" 
        SpotSizeFraction="0.05" Legends="true" PhotonCloud="false" 
        ExportAngles="true" ExportWavelengths="true" />
    <PhotonDump Filename="dump_%o_@READABLE_CONFIGKEY@.csv" Export="no" />
    <XML Filename="xml_%o_@READABLE_CONFIGKEY@.scx" 
        ExportCustomTraces="true" ExportPreProcessed="true" 
        DisplayCustomTraces="false" DisplayPreProcessed="false" />
</Output>
```

##### Help on the parameters
* **Filename:** A {[[String|SCX-Type String]]} with the path to where the file should be written. The occurrence of `%o` will be overwritten with information (usually the `Tag` attribute, sometimes extended with some other information) on the Object the export works at. The `X3D` export works on the `ObjectEnvironment`, and will therefore replace `%o` with the tag (if any) of the `ObjectEnvironment`.
* **Export[Type]:** A {[[Boolean|SCX-Type Boolean]]}, describing whether or not to perform the specific export.
* **Display[Type]:** Will display the data of [Type] on the screen when running `Scientrace-XML`.
* **[Type]WriteMode:** An {[[Enum|SCX-Type Enum]]} that can be "append" or "write", which will resp. append or overwrite any existing file with data.
* **Resolution:** A {[[Float|SCX-Type Float]]} that defines the `bin size` of the angle `Histogram`. If, for example, a `bin size` of `1.5` is defined, a Histogram with `90/1.5 = 60` bins is created in which all incoming angles are collected.
* **Grid:** A {[[Boolean|SCX-Type Boolean]]}, whether or not to draw a grid on the surface that is exported in the SVG.
* **SpotSizeFraction:** A {[[Float|SCX-Type Float]]} that defines the size of the spots with intensity 1 (other intensities are scaled relative to this).
* **Legends:** A {[[Boolean|SCX-Type Boolean]]}, whether or not to export separate legend files with the SVG file(s).
* **PhotonCloud:** A {[[Boolean|SCX-Type Boolean]]}, whether or not to make the spots semi-transparent, which may produce a "foggy like" image. The inner 25% (in terms of radius) of the spots will still be exported "solid". This helps the interpretation and reading the tooltips on the SVG with the right spot.

##### Table with all types mentioned above
