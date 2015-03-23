
# bicrystal.py #
Generates bicrystals.
This script has been used to generate only symmetric tilt and twist GBs in cubic systems.
Nonetheless, it has a lot of options.
Running the script without any parameters prints help (but the help is not complete).

### Example 1 ###
Generate diamond bicrystal:
  * rotation axis [100],
  * median plane (011), i.e. its a tilt boundary,
  * Σ=13 (pick the lowest rotation angle for Σ=13),
  * min. dimensions: 0.8 x 0.8 x 3 nm,
  * do not adjust z dimension
  * add 1.0nm vacuum in z dimension
  * if two atoms are in a distance smaller than 0.5, remove one of them
```
bicrystal.py 100 m011 13 0.8 0.8 3 nozfit remove:0.5 vacuum:1.0 lattice:diamond d13-ini.cfg
```

The GB is constructed at the z=0 plane, so you may want to shift it under PBC before visualization, like in the nacl.cfg case above.

![http://gosam.googlecode.com/svn/wiki/d13-ini.png](http://gosam.googlecode.com/svn/wiki/d13-ini.png)

### Example 2 ###
Let's now try to construct \<110> symmetric tilt grain boundaries in Cu, similar to that in the paper: M. Tschopp _et al_., Acta Materialia 55 (2007) 3959-3969.
Let's pick Σ267 (11,11,5) θ=144.4° boundary (Fig. 3f).
To learn more about \<110> Σ267 GBs, use csl.py:

```
$ ./csl.py 110 267
m=22  n= 5  35.636
m=13  n= 7  74.579
m=14  n=13 105.421
m= 5  n=11 144.364
```

The m and n integers are used to generate boundaries (see Grimmer, Acta Cryst. (1984) A40, 108). m,n can be used as a bicrystal.py parameter, instead of the Σ.
In this case: `5,11`.

If the rotation axis is [110], the (11,11,5) plane does not contain the axis, so to have tilt boundary, we use the equivalent (11,-11,5) plane.

The final command is
```
./bicrystal.py 1,1,0 11,-11,5 5,11 2 2 3 lattice:cu out.cfg
```
And we got GB with the 5 macroscopic degrees of freedom the same as in the Fig. 3f.

![http://gosam.googlecode.com/svn/wiki/cu267.png](http://gosam.googlecode.com/svn/wiki/cu267.png)

The system is periodic and there are two GBs. To get only one GB use the `vacuum` option, as in the previous example.

As you can see, in this geometrical construction some GB atoms are very close to each other. This system is clearly not a realistic model of the GB. The `remove` option (see the previous example) can remove the atoms that are too close to each other, but this is only the first step (and this step may not be necessary) to create realistic models.

The complete procedure that we used to prepare GBs is described in the paper:<br>
M. Wojdyr _et al_, Energetics and structure of \<001> tilt grain boundaries in SiC,
[Modelling Simul. Mater. Sci. Eng. 18 075009 (2010)](http://dx.doi.org/10.1088/0965-0393/18/7/075009)
