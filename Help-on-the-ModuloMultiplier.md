A [[Spectrum|SCX-Element-Spectrum]] usually has a large number of "Wavelength" elements/entries. The ModuloMultiplier tells the XML interpreter in what order to read them. The way this happens is quite simple, each `N`th entry read, is number `N*ModuloMultiplier % ListLength` from the list.

## Example
If the theory is complex, let's have an example:
```
<Spectrum>
<Wavelength nm="100" intensity="10" />
<Wavelength nm="200" intensity="9" />
<Wavelength nm="300" intensity="8" />
<Wavelength nm="400" intensity="7" />
<Wavelength nm="500" intensity="6" />
<Wavelength nm="600" intensity="5" />
<Wavelength nm="700" intensity="4" />
<Wavelength nm="800" intensity="3" />
</Spectrum>
```

Since this spectrum has 8 entries, so `ListLength = 8` in the formula above. If, Say, we perform a simulation with 12 traces and this spectrum has the `ModuloMultiplier="1"` as attribute, the following traces will be used in the simulation:
```
<Wavelength nm="100" intensity="10" />
<Wavelength nm="200" intensity="9" />
<Wavelength nm="300" intensity="8" />
<Wavelength nm="400" intensity="7" />
<Wavelength nm="500" intensity="6" />
<Wavelength nm="600" intensity="5" />
<Wavelength nm="700" intensity="4" />
<Wavelength nm="800" intensity="3" />
<Wavelength nm="100" intensity="10" />
<Wavelength nm="200" intensity="9" />
<Wavelength nm="300" intensity="8" />
<Wavelength nm="400" intensity="7" />
```

Note that the short wavelength elements of the spectrum are used more often. This might influence the results in an undesired manner.

A solution to this "problem" is to use a larger ModuloMultiplier value. E.g., when `ModuloMultiplier="3"` is used, the following order will appear:
```
<Wavelength nm="300" intensity="8" />
<Wavelength nm="600" intensity="5" />
<Wavelength nm="100" intensity="10" />
<Wavelength nm="400" intensity="7" />
<Wavelength nm="700" intensity="4" />
<Wavelength nm="200" intensity="9" />
<Wavelength nm="500" intensity="6" />
<Wavelength nm="800" intensity="3" />
<Wavelength nm="300" intensity="8" />
<Wavelength nm="600" intensity="5" />
<Wavelength nm="100" intensity="10" />
<Wavelength nm="400" intensity="7" />
```

Note that the double wavelengths are no longer resp. `100,200,300,400`, but are now `300,600,100,400` nm.

A comparable procedure would occur for `ModuloMultiplier="5"`, where the double entries are `500,200,700,400`. ModuloMultiplier values `2`, `4` and `6` are not allowed (**and will produce an error!**), as they all share prime divisors with the number of elements (8) which is not allowed as only a subset of the entire spectrum would result.