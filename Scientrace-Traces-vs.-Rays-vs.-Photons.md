Sometimes it's helpful when the nomenclature of a project is explained. As the words _trace_, _ray_ and _photon_ might sound similar in a way, or might be confusing in other ways, here's a brief description of what is meant in the Scientrace context.

## No Photons
It's tempting to speak about _photons_ when performing ray tracing simulations. Nevertheless, in the Scientrace terminology it was chosen not to use this expression for several reasons:
##### "Photons splitting"
In Scientrace, upon partial reflection or absorption, a part of a ray may be transmitted or absorbed, whereas the remainder is for example reflected. The wavelength of the reflected trace is still equal to that of the incoming trace. It would feel really bad to assign this behaviour to photons, where there's a direct relation between the wavelength and the energy of this elementary particle.
##### Spectra
In some situations, it is useful to simulate a well defined spectrum (e.g. [Air Mass 1.5](http://rredc.nrel.gov/solar/spectra/am1.5/)). In these cases, the intensity of a ray can be adjusted (weighed) in order to preserve this intensity distribution among the different wavelengths. If this distribution had to be achieved by simulating a large number of photons with their respective energies (correlating to the photon wavelengths), the number of traces for a single simulation will sky rocket in order to have an acceptable resolution for the spectrum. By simply manually assigning intensities to the individual traces, regardless their wavelengths, significantly faster simulations can be performed using benchmark spectra.

## Rays and Traces
This is where it might get a bit confusing, but the difference is relevance nevertheless.

##### One ray, at least one trace
Within Scientrace, a "trace" is a linear pathway. Traces are the building blocks of a ray. 

##### Example
Imagine a ray coming from a light source, having two partial reflections on the entering and leaving (which partial reflection will again reflect within the prism, but let's ignore that for now) of a dielectric volume, after which being fully absorbed at an absorbing surface.

(At least) 5 traces have been constructed to describe the path of this ray.

1. Source -> Prism enter surface
1. Prism enter surface -> partial reflection away from the prism into a void
1. Prism enter surface -> refracted beam to prism leave surface
1. Prism leave surface -> internal reflection to another prism leave surface (which further interaction is ignored now)
1. Prism leave surface -> absorption at an absorbing surface

## Beams
A final short remark might be made on the word "beam". This term is sometimes used to describe a collection of rays. When a light source is simulated using a collection of rays (parallel, or with a given angular distribution), this entire set may be referred to as a _beam_.