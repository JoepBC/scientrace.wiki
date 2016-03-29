### The CSV source
When a spectrum is saved as a comma separated value (csv) file, something like this is produced (a semicolon was used as a separator char, but this could also be something else):
```
280;2.6837973632361E-017 
290;3.30220032946954E-006
300;0.0279995932
310;0.6780056
320;2.195142
330;4.51911
340;5.34726
350;6.40832
360;7.0535
370;9.17732
380;9.35597
390;9.82025
400;10.44855
410;8.94928
420;9.60684
430;9.02816
440;10.88011
```

### Replacing the lines with Wavelength sub-elements
Now, open this file using [http://vim.org/ Vim], and perform the following command:
```
:%s/^\(.\+\);\(.\+\)$/\t<Wavelength nm="\1" Intensity="\2"\ \/>/g
```

The semicolon (`;`) above can be replaced by any other separator character.

### Creating the spectrum top-element
Enclose the result in:
```
<Spectrum Class="User" Tag="a_recognizable_name" TotalIntensity="1" ModuloMultiplier="499">
<!-- created contents here --> 
</Spectrum>
```

Alter `Tag`, `TotalIntensity` and `ModuloMultiplier` as desired and your spectrum file is ready.

[[Help on the ModuloMultiplier]]

### Removing empty csv lines
In some cases you might start with a csv file with some empty entries, sometimes divided with the comma, tab or semicolon cell separator. To clean up your file efficiently use this command in `Vim`:
```
:%s/^;\n//g
```
Where the `;` is to be replaced with a `,` in case of a comma separator or `\t` for tab separators. Empty lines without anything are (obviously) removed using:
```
:%s/^\n//g
```
