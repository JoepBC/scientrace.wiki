Scientrace features a first order approach to simulate polarisation.

## First order approach
The limits to this "first order approach" are because of the lack of "phase" for _photons/rays_ (please study [[Scientrace Traces vs. Rays vs. Photons]] for details).

### 3D Wave Decomposition
Any trace has at least one (at the special occurrence of linearly polarised light), but usually two polarisation components for the electric vectors. When describing the physics in a common (more accurate) approach, one would assign a phase to each polarisation component.

### The relevance of phase
The relevance of this phase, and thereby the limitation of this first order approach, is best demonstrated with the example of two special cases:
1. When two components are "in phase", the addition of the resp. sines in three dimensional space results into a single linear wave (see (https://en.wikipedia.org/wiki/Linear_polarization) for more details).
2. When two components have an exact opposite phase, the addition of the resp. sines in three dimensional space results into an elliptically or (in the case of equal length vectors) circularly polarised wave (see (https://en.wikipedia.org/wiki/Elliptical_polarization) or (https://en.wikipedia.org/wiki/Circular_polarization) for more information).

Yet. Due to the lack of phase information, Scientrace will interpret every trace as if the decomposition components create a _perfect_ elliptical or circular wave.

## Polarisation behaviour of Scientrace

At the interface of a dielectric (the only materials that currently influence the polarisation of a ray), the polarisation vector(s) of a trace will be decomposed to a "p" (_parallel_, or _"within the plane of reflection/refraction"_) and "s" (_senkrecht_, "orthogonal to/out of the plane ...") vector. Based on Fresnel's laws of refraction, these decomposed vectors will have their individual behaviour upon reflection/refraction. 

After calculating the directions and intensities of the reflected and/or refracted (if any) traces, the resp. "s" and "p" vectors of these new traces become the new polarisation decomposition vectors.

## When is this a problem?
In some special cases, this "lack of information" can cause significant errors to the result.

Imagine a setup where a trace is (partially) polarised. If the "s" vector upon interaction with dielectric surface is (for example) exactly at 45 degrees of both decomposition vectors, the "s" and "p" decomposition intensities (technically: electric vector amplitudes) of the trace will be rendered equal. The traces of the reflected and (if any) refracted ray will therefor also have a circularly (due to the "magic" 45 degrees angle) polarised wave. If phase had been included, the composition of the new waves for the traces would have resulted in new (partially) polarised traces.

Nevertheless, this first order approach is most likely to produce better results at all times than former implementations of Scientrace where all traces would always be interpret as if they were homogeneously polarised.

## Find out how it's done in the code
Based on the theory as described by Eugene Hecht in his fourth edition of the book "Optics" and Francis A. Jenkins and Harvey E. White's (also fourth edition) of the book "Fundamentals of Optics", the above has been implemented in [scientrace-lib/DielectricSurfaceInteraction.cs](https://github.com/JoepBC/scientrace/blob/master/source/scientrace-lib/DielectricSurfaceInteraction.cs).