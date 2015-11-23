## General
```<Spectrum ModuloMultiplier="313" Tag="a_name_for_this_spectrum" />```
* **ModuloMultiplier:** This {[[Integer|SCS-Struct Integer]]} value describes the way the entries in the spectrum are "loaded". For some LightSource instances, this can be relevant. For example, the Spiral class in the LightSource will add the entries starting at the center, and moving all the way to the edge along the spiral. If all entries in the spectrum would be taken one by one, in the normal order, this may produce rainbows 

### Class: static
Contains only a single wavelength. Please note that the length should be given in meters, so 500 nanometers should be written as 500E-9 (or 0.0000005, which is not so readable...)
```
	<Spectrum Class="static" Wavelength="500E-9" />
```

### Class: range
Note that the "range" spectrum, as an exception, IS defined in nanometres (not in meters). 
```
	<Spectrum Class="range" From="350" To="1750" EntryCount="100" />
```
* **EntryCount:** An {[[Integer|SCS-Struct Integer]]} with the number of entries in the spectrum. In the example above, the spectrum is divided in 100 wavelengths with `(1750-350)/100 = 14` nm in between eeach.

### Class: user
This class allows the user to input all desired wavelengths and there resp. intensities by hand. This can be done inline or by referring to an external file path. The latter is suggested if the spectrum is used for more than one simulation.