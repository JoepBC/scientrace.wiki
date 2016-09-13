# Create the polyhedrons 

When the examples are copied to the user home directory as explained in [[How To Get Started]], we can start examining the polyhedron examples.

To, for example, create a nice 3D truncated icosahedron, we should remove all existing output data first, in order to ensure that the files to be viewed are actually created by scientrace. After that, the scientrace-xml interpreter is run with the desired scx file as argument:
~~~
~/Documents/scientrace/examples$ cd polyhedrons
~/Documents/scientrace/examples/polyhedrons$ rm *.x3d *.png
~/Documents/scientrace/examples/polyhedrons$ scientrace-xml truncated_icosahedron.scx 
~~~

Which will probably produce something like:
~~~
>>> loading configuration file: truncated_icosahedron.scx
WARNING: No lightsource has been defined
32 out of 48 non-duplicate borders preserved (16 duplicates disposed)
ComplexBorder gridline count: 102 out of 184
Writing X3D to: ./3dview_truncated_icosahedron.x3d
[Done] .
~~~

You may use `view3dscene` to open the exported X3D file:
~~~
~/Documents/scientrace/examples$ view3dscene 3dview_truncated_icosahedron.x3d
~~~

This will probably hook you off with a nice Buckminsterfullerene molecule structure (or as the mathematicians would call it: truncated icosahedron) like this:
![view3dscene screenshot of the truncated icosahedron X3D export](https://raw.githubusercontent.com/JoepBC/scientrace/gh-pages/images/view3dscene_truncated_icosahedron.png)

# How was it constructed?

The [truncated icosahedron](https://github.com/JoepBC/scientrace/blob/master/example_simulations/polyhedrons/truncated_icosahedron.scx) is actually quite a difficult example to start with - although it is a pretty example that demonstrates the power the vector transformations in Scientrace. The method that was used to construct this object is to enclose a volume by defining its planes. The truncated icosahedron can be produced by combining the regular polyhedrons _dodecahedron_ (the 3D figure built out of 12 pentagons) and the _icosahedron_ (the 3D figure built out of 20 equilateral triangles) using the right scale and orientations. In order to understand the truncated icosahedron, the examples of the [dodecahedron](https://github.com/JoepBC/scientrace/blob/master/example_simulations/polyhedrons/dodecahedron.scx) and the [icosahedron](https://github.com/JoepBC/scientrace/blob/master/example_simulations/polyhedrons/icosahedron.scx) might help. So in short:

|dodecahedron| icosahedron | dodecahedron + icosahedron = truncated icosahedron |
|------------|---------------|-------------------------|
| ![dodecahedron](https://raw.githubusercontent.com/JoepBC/scientrace/master/example_simulations/polyhedrons/3dview_dodecahedron.png) | ![icosahedron](https://raw.githubusercontent.com/JoepBC/scientrace/master/example_simulations/polyhedrons/3dview_icosahedron.png) | ![truncated icosahedron](https://raw.githubusercontent.com/JoepBC/scientrace/master/example_simulations/polyhedrons/3dview_truncated_icosahedron.png) |

But I'd suggest to start with the easiest polyhedron structure: the ordinairy [Cube](https://github.com/JoepBC/scientrace/blob/master/example_simulations/polyhedrons/cube.scx).

![Cube](https://raw.githubusercontent.com/JoepBC/scientrace/master/example_simulations/polyhedrons/3dview_cube.png)
