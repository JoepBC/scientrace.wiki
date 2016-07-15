Objects are made of _materials_. Materials can be defined in two ways, as an attribute, e.g.:
```
<!-- this prism will simply absorb all light at the first surface -->
<Prism Material="black">
<Location xyz="10;-50;10" />
<Length xyz="0;100;0" />
<Width xyz="10;0;0" />
<Height xyz="5;0;5" />
</Prism>
```

or, whenever more details are required, as a class:
```
<!-- this prism will cause some serious dispersion upon incident white light irradiation -->
<Prism>
<Location xyz="10;-50;10" />
<Length xyz="0;100;0" />
<Width xyz="10;0;0" />
<Height xyz="5;0;5" />
<Material Class="NFormula" Formula="1.5+(nm*0.01)" 
    Tag="Some fictive, extremely dispersive, dielectric material" />
</Prism>
```

## Some Attribute 

## NFormula Class

Some fictive, extremely dispersive, dielectric material
```
<Material Class="NFormula" Formula="1.3+nm*0.002"  
    Tag="Some fictive, extremely dispersive, dielectric material" />
```

Example of the refractive index of BK7 glass, with a formula found on [www.refractiveindex.info](http://refractiveindex.info/?shelf=glass&book=BK7&page=SCHOTT):
```
<Material Class="NFormula" 
    Formula="sqrt(1+1.03961212/(1-0.00600069867/x.^2)+0.231792344/(1-0.0200179144/x.^2)+1.01046945/(1-103.560653/x.^2))"  
    Tag="BK7 expression from http://refractiveindex.info/?shelf=glass&amp;book=BK7&amp;page=SCHOTT"   
 />
```
Example of the refractive index of PMMA, with a formula found on [www.refractiveindex.info](http://refractiveindex.info/?shelf=organic&book=poly(methyl_methacrylate)&page=Szczurowski):
```
<Material Class="NFormula"   
    Formula="sqrt(1+0.99654/(1-0.00787/x.^2)+0.18964/(1-0.02191/x.^2)+0.00411/(1-3.85727/x.^2))"  
    Tag="PMMA expression from http://refractiveindex.info/?shelf=organic&amp;book=poly(methyl_methacrylate)&amp;page=Szczurowski"   
/>
```