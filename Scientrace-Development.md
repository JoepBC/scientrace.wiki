# Modify the source using Monodevelop:
To download and modify/compile the Scientrace source at a debian-based Linux distribution, the following steps should suffice:
```
git clone https://github.com/JoepBC/scientrace
sudo apt-get install monodevel mono-devel monodevelop-nunit
monodevelop scientrace/source/scientrace-suite.sln 
```

# Installing at a debian-based Linux distribution:
(change the .deb filename with the latest version at https://github.com/JoepBC/scientrace/tree/master/dist)
```
wget https://github.com/JoepBC/scientrace/raw/master/dist/scientrace_0.8.3-1_all.deb
dpkg -i scientrace_0.8.3-1_all.deb
```


The set of [[Object3D]] subclasses currently available in Scientrace allows for the construction of many setups. Nevertheless, important shapes might still not exist (yet).

In order to use a new kind of object, both [[scientrace-lib|About_Scientrace Library]] and [[scientrace-xml|About_Scientrace-XML]] must be extended with these new objects in order to simulate their behavior and access them using Scientrace XML.