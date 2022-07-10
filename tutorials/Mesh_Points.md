- `Points/smooth_point_set` : Smoothes a pointset by projection onto local planes.

  | arg name | type | description |
  |----------|------|-------------|
  | nb_iterations | unsigned int | number of smoothing iterations. |
  | nb_neighbors | unsigned int | number of neighbors for estimating tangent plane. |


- `Points/reconstruct_surface_SSSR` : Reconstructs a surface from a point set using Simple and Scalable Surface Reconstruction.

  | arg name | type | description |
  |----------|------|-------------|
  | radius | double | search radius for neighborhoods (in % of bbox diagonal) |
  | nb_iterations | unsigned int | number of smoothing iterations |
  | nb_neighbors | unsigned int | number of neighbors for estimating tangent plane |


- `Points/reconstruct_surface_Poisson` : Reconstructs a surface from points and normals using Misha Kahzdan s Screened Poisson Reconstruction.

  | arg name | type | description |
  |----------|------|-------------|
  | reconstruction | OGF::NewMeshGrobName | the name of the reconstructed surface |
  | depth | unsigned int | the depth of the octree, 8 is the default value, use 10 or 11 for highly detailed models |


- `Points/reconstruct_surface_Delaunay2d` : Reconstructs a surface from points using a 2D Delaunay triangulation. Can be used for Digital Elevation Models.


- `Points/estimate_normals` : Estimates the normal vector to a point-sampled surface using K nearest neighbors. The computed normals are stored in the  normal  attribute.

  | arg name | type | description |
  |----------|------|-------------|
  | nb_neighbors | unsigned int | number of nearest neighbors (K). |
  | reorient | bool | if true, try to enforce coherent normal orientations by propagation over the KNN graph. |


- `Points/sample_surface` : Creates a pointset that samples a surface.

  | arg name | type | description |
  |----------|------|-------------|
  | points | OGF::NewMeshGrobName | the created pointset |
  | copy_normals | bool | if set, normals are copied from the surface |
  | nb_points | unsigned int | number of points |
  | Lloyd_iter | unsigned int | number of Lloyd iterations for CVT. |
  | Newton_iter | unsigned int | number of Newton iterations for CVT. |
  | Newton_m | unsigned int | number of inner Newton iterations for CVT. |


- `Points/sample_volume` : Creates a pointset that samples a volume.

  | arg name | type | description |
  |----------|------|-------------|
  | points | OGF::NewMeshGrobName | the created pointset |
  | nb_points | unsigned int | number of points |
  | Lloyd_iter | unsigned int | number of Lloyd iterations for CVT. |
  | Newton_iter | unsigned int | number of Newton iterations for CVT. |
  | Newton_m | unsigned int | number of inner Newton iterations for CVT. |


- `Points/create_vertex` : Creates a new vertex at given coordinates.

  | arg name | type | description |
  |----------|------|-------------|
  | x | double | , y , z the coordinates of the point |
  | y | double | N/A |
  | z | double | N/A |


