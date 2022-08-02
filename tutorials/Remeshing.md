# Surface Remeshing and Repair

## Remeshing

[[https://github.com/BrunoLevy/geogram/wiki/tutorials/Remeshing.png]]

Graphite has several remeshing methods:

- **Remesh smooth**: (`Surface/Remesh/remesh smooth`) well adapted to scanned
  meshes. It generates a curvature-adapted mesh. One specifies the desired
  number of vertices. In addition, one may tune size adaptation and anisotropy
  (see image above);

- **decimate**: (`Surface/Remesh/decimate`) simplifies a dense mesh by
  snapping the vertices on a grid and merging identical vertices. One can
  specify the resolution of the grid (`nb bins`).

## References

- [Graphite surface commands reference](https://github.com/BrunoLevy/GraphiteThree/wiki/Mesh#surface)
- [Geogram programmer's tutorial on remeshing](https://github.com/BrunoLevy/geogram/wiki/Remeshing) (see also references herein)

