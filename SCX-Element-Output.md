### Example
Below are the values for the different output elements and their default values.
```
<Output Path="out">
    <X3D Filename="3dview_%o_@READABLE_CONFIGKEY@.x3d" Export="true" DrawAxes="no"
                LineWidth="0" DrawArrows="no">
                <!-- DrawArrows is only relevant when LineWidth > 0 -->
 		<CameraFrom xyz="-7;0;0.4" />
    </X3D>
    <YieldData Filename="data_@BATCH_ID@_%o" 
        HTMLWriteMode="append" ExportHTML="true" 
        ExportCSV="true" CVSWriteMode="append" />
    <SVG Filename="pdp_%o_@READABLE_CONFIGKEY@.svg" Export="yes" Grid="true" 
        SpotSizeFraction="0.05" Legends="true" PhotonCloud="false" 
        ExportAngles="true" ExportWavelengths="true" />
    <PhotonDump Filename="dump_%o_@READABLE_CONFIGKEY@.csv" Export="no" />
    <XML Filename="xml_%o_@READABLE_CONFIGKEY@.scx" 
        ExportCustomTraces="false" ExportPreProcessed="false" 
        DisplayCustomTraces="false" DisplayPreProcessed="false" />
    <Histogram Export="yes" Filename="histogram_@BATCH_ID@_%o.csv" 
        Resolution="1.0" FromAngle="0" ToAngle="180" />
    <Hist2 Export="yes" Resolution="0.25" FromAngle="0" 
        ToAngle="15" Filename="hist2d_filename" Tag="hires">
        <Ref xyz="1;0;0" /></Hist2>
</Output>
```

##### Help on the parameters
* **Filename:** A {[[String|SCX-Type String]]} with the path to where the file should be written. The occurrence of `%o` will be overwritten with information (usually the `Tag` attribute, sometimes extended with some other information) on the Object the export works at. The `X3D` export works on the `ObjectEnvironment`, and will therefore replace `%o` with the tag (if any) of the `ObjectEnvironment`.
* **DrawAxes:** A {[[Boolean|SCX-Type Boolean]]} that defines whether the `x`,`y` and `z` axes are drawn/marked in the X3D output.
* **CameraFrom:** an example of available [[Camera Settings]] that define how the exported 3D environment is viewed.
* **LineWidth:** A {[[Float|SCX-Type Float]]}  to change trace-line width and draw cylinders for bolder lines in the X3D export (normal line, with LineWidth="0", uses a different X3D element for export, has a single pixel width regardless the zoom level).
* **DrawArrows:** A {[[Boolean|SCX-Type Boolean]]}, set "yes" for LineWidth>0 to draw small cones at the center of each line.
* **Export[Type]:** A {[[Boolean|SCX-Type Boolean]]}, describing whether or not to perform the specific export.
* **Display[Type]:** Will display the data of [Type] on the screen when running `Scientrace-XML`.
* **[Type]WriteMode:** An {[[Enum|SCX-Type Enum]]} that can be "append" or "write", which will resp. append or overwrite any existing file with data.
* **Grid:** A {[[Boolean|SCX-Type Boolean]]}, whether or not to draw a grid on the surface that is exported in the SVG.
* **SpotSizeFraction:** A {[[Float|SCX-Type Float]]} that defines the size of the spots with intensity 1 (other intensities are scaled relative to this).
* **Legends:** A {[[Boolean|SCX-Type Boolean]]}, whether or not to export separate legend files with the SVG file(s).
* **PhotonCloud:** A {[[Boolean|SCX-Type Boolean]]}, whether or not to make the spots semi-transparent, which may produce a "foggy like" image. The inner 25% (in terms of radius) of the spots will still be exported "solid". This helps the interpretation and reading the tooltips on the SVG with the right spot.
* **Resolution:** A {[[Float|SCX-Type Float]]} that defines the `bin size` of the angle `Histogram`. If, for example, a `bin size` of `1.5` is defined, a Histogram with `90/1.5 = 60` bins is created in which all incoming angles are collected.
* **FromAngle / ToAngle:** {[[Float|SCX-Type Float]]} values that define the range of angles to include in the Histogram. The "full range" is 0 to 180. Values > 90 are entering the surface from the back. All values are "floored", e.g. all values between `0` and `0.99` are added to bin `0` and so on.
* **Ref:** A {[[Vector|SCX-Element Vector]]} defining a reference vector to base the decomposition-angles. The Hist2D element will calculate decomposed incident angles for two orthogonal planes. These planes are both orthogonal to the element's surface. One of these planes will also be orthogonal to this reference vector. The default value for the reference vector is [1;0;0].

##### Table with all [Type]'s mentioned above
| Type Name | Description |
|-----------|-------------|
| HTML      | Data on the efficiency of a system can is exported to HTML tables |
| CSV       | Data on the efficiency of a system can be exported to Comma Separated Value (CSV) files |
| CustomTraces | The rays emitted by a light source can also be exported as a `custom` Class [[LightSource|SCX-Element LightSource]]. This does not only allow exact reproduction of the experiment, it might also allow to distill small amounts of beams from the total, in order to better examine their behaviour in e.g. the X3D export. |
| PreProcessed | After the SCX file is PreProcessed, all @VARIABLES@ have been replaced by their actual values. This `PreProcessed` XML can be exported for troubleshooting or other purposes. |
| Wavelengths | At this setting, the SVG or Photon Distribution Plot (PDP) assigns a colour to each spot based on the wavelength of the ray. Infrared values are drawn as grey-values. Consult the Wavelength Legend for reference. |
| Angles    | At this setting, the SVG or Photon Distribution Plot (PDP) assigns a colour to each spot based on the angle of incidence of the ray. The darker the colour, the smaller the angle with the surface normal. Consult the ColourWheel for reference. |