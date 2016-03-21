## General
```<Spectrum ModuloMultiplier="313" Tag="a_name_for_this_spectrum" />```
##### Help on the parameters
* **ModuloMultiplier:** This {[[Integer|SCX-Type Integer]]} value describes the way the entries in the spectrum are "loaded". For some LightSource instances, this can be relevant. For example, the Spiral class in the LightSource will add the entries starting at the center, and moving all the way to the edge along the spiral. If all entries in the spectrum would be taken one by one, in the normal order, this may produce rainbows. In addition, if the number of traces in a simulation is not orders of magnitude larger than the amount of entries in a spectrum, the set of used spectrum elements can produce misleading results. See the [[Help on the ModuloMultiplier]] page for more details.

### Class: static
Contains only a single wavelength. Please note that the length should be given in meters, so 500 nanometers should be written as 500E-9 (or 0.0000005, which is not so readable...)
```
	<Spectrum Class="static" Wavelength="500E-9" />
```
##### Help on the parameters
* **Wavelength:** a {[[Float|SCX-Type Float]]} with the static wavelength in **meters** (e.g. 600nm becomes `600E-9`).

### Class: nmrange
Note that the "nmrange" spectrum, as an exception, IS defined in nanometres (not in meters). 
```
	<Spectrum Class="nmrange" From="350" To="1750" EntryCount="100" />
```
##### Help on the parameters
* **EntryCount:** An {[[Integer|SCX-Type Integer]]} with the number of entries in the spectrum. In the example above, the spectrum is divided in 100 wavelengths with `(1750-350)/100 = 14` nm in between eeach.

### Class: user
This class allows the user to input all desired wavelengths and their resp. intensities _by hand_. This can be done inline or by referring to an external file path. The latter is suggested if the spectrum is used for more than one simulation.
```
<Spectrum Class="user" XMLData="/home/user/Documents/scientrace/spectra/am15.spectrum">
    <Wavelength Intensity="0.501" nm="500" />
    <Wavelength Intensity="0.422" m="600E-9" />
    <Wavelength Intensity="0.745" nm="700" />
</Spectrum>
```
##### Help on the parameters
* **Wavelength:** every entry get an element like this, specifying the (relative) `Intensity` ({[[Float|SCX-Type Float]]}) of the spectrum-entry, and the wavelength in `m` ({[[Float|SCX-Type Float]]}) _OR_ `nm` ({[[Float|SCX-Type Float]]}).
* **XMLData:** Instead of the inline example above, a spectrum can be defined in a separate file. This file should have a `<Spectrum>` top-element, with wavelength entries as described above.

## Create Spectrum XML using the Vim editor
Nobody likes to write hundreds of lines of XML. Let's let the computer do the work for us. This can be done by [[Using Vim to converting a CSV file to Scientrace XML]].