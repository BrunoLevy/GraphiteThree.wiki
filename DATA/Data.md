# GraphiteThree example data

[[data.png]]

- [armadillo.ply](https://github.com/BrunoLevy/GraphiteThree/wiki/DATA/armadillo.ply) (raw scanned pointset from Stanford archive)
- [bunny.ply](https://github.com/BrunoLevy/GraphiteThree/wiki/DATA/bunny.ply) (raw scanned pointset from Standord archive)
- [horse.ply](https://github.com/BrunoLevy/GraphiteThree/wiki/DATA/horse.ply) (pointset with very irregular density)

[[bimba.png]]

- [bimba.ply](https://github.com/BrunoLevy/GraphiteThree/wiki/DATA/bimba.ply) (from Aim@Shape shape repository) multiple overlapping range images with their connectivity


## Utility
- [merge_scans.cpp](https://github.com/BrunoLevy/GraphiteThree/wiki/DATA/merge_scans.cpp)
    *Utility to merge registered point sets from Stanford scanning archives*

## Links

- [Stanford Scanning Archives](http://graphics.stanford.edu/data/3Dscanrep/)
     *Use `merge_scans.cpp`. Some `ply` files will need to be
      converted to ASCII before*

- [Farman Institute 3D Point Sets](https://www.ipol.im/pub/art/2011/dalmm_ps/)
     *For each pointset, just concatenate all `.asc` files into a
      single file (with extension `.xyz` and load it in Graphite*