I'll extend this page later, but for now, the easiest way to get started using Scientrace is for Debian/Ubuntu/Linux Mint or other up-to-date Deb-based distro's at a recent release to download the .deb package.

# Other distro's: Compiling from source
If you run another OS or distro, you might need to compile the C# code yourself. Scientrace was developed using `Mono 4.0.4` with framework `Mono/.NET 4.5`. It is very likely though that older versions might also work, but in case of trouble, try that one. A simple "`make`" in the "`source`" dir (https://github.com/JoepBC/scientrace/tree/master/source) should work. So e.g. using Linux/Unix, the following should work (and no root access is needed):
```
~$ git clone https://github.com/JoepBC/scientrace/
~$ cd scientrace/source/
~/scientrace/source$ make
```

# Debian based distro's: Downloading and installing

Download the latest .deb package here: https://github.com/JoepBC/scientrace/tree/master/dist

Install the deb package with all mandatory repositories (replace the .deb name below with that of the downloaded .deb package if different). In addition, install `view3dscene` as it is a very useful viewer for X3D files. 
~~~
~$ sudo apt-get install view3dscene
~$ sudo gdebi scientrace_0.6.4-5_amd64.deb
~~~

You will notice something like the following when running gdebi:
~~~
# gdebi scientrace_0.6.4-5_amd64.deb 
Reading package lists... Done
Building dependency tree        
Reading state information... Done
Building data structures... Done 
Building data structures... Done 
Requires the installation of the following packages: cli-common libmono-corlib4.5-cil libmono-i18n-west4.0-cil libmono-i18n4.0-cil libmono-posix4.0-cil libmono-security4.0-cil libmono-system-configuration4.0-cil libmono-system-core4.0-cil libmono-system-security4.0-cil libmono-system-xml-linq4.0-cil libmono-system-xml4.0-cil libmono-system4.0-cil mono-4.0-gac mono-gac mono-runtime mono-runtime-common mono-runtime-sgen 

The Scientrace Ray Tracer Suite
 A vector based programmable 3D ray tracer suite. This consists of:
   * The Scientrace library (scientrace-lib)
   * The XML interpreter (scientrace-xml) for scientrace-lib
   * The Scientrace BatchExploder (scientrace-batchexploder)
   * Some example simulations (in /usr/lib/scientrace/example_simulations)
Do you want to install the software package? [y/N]:
~~~

# Copying the examples to a local dir

Copy the contents (including all subdirs) of `/usr/lib/scientrace/example_simulations` to a local dir, and study the contents of the EXAMPLES_README.txt file. For example:
~~~
~$ mkdir ~/Documents/scientrace/
~$ mkdir ~/Documents/scientrace/examples/
~$ cd ~/Documents/scientrace/examples/
~/Documents/scientrace/examples$ cp -a /usr/lib/scientrace/example_simulations/* .
~/Documents/scientrace/examples$ less EXAMPLES_README.txt 
~~~

# Study an example

To, for example, create a nice 3D truncated icosahedron, you could do the following (note that any existing output is removed first, in order to ensure that the files to be viewed are actually created by scientrace):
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

## What does this have to do with ray tracing?

Well, actually not much yet. But Rome wasn't built in a day either. These examples demonstrate how shapes can be constructed. I will add a tutorial with an example using a light source and the output of the optical simulations soon. 

Can't wait? Check out the examples `polarizing_plates` (which demonstrates how polarisation can influence an optical system) and `grid_finger_reflections` in the examples dir. Parse the `.bex` files using `scientrace-batchexploder` and the `.scx` files using `scientrace-xml`. Note that whenever there's a `.bex` file present, this will probably use the `.scx` file as a template, to create a series of new `.scx` files to be parsed by `scientrace-xml` one by one, or all at once using `scientrace-xml-all` (which will parse and simulate all `.scx` files in the current dir).