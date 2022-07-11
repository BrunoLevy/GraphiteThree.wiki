# Points commands

## Preprocessing

- `Points/Preprocessing/smooth_point_set` : Smoothes a pointset by projection onto local planes.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | nb_iterations | unsigned int | 1 | number of smoothing iterations. |   |
  | nb_neighbors | unsigned int | 30 | number of neighbors for estimating tangent plane. |   |


- `Points/Preprocessing/detect_outliers` : Marks isolated points as selection.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | nb | unsigned int | 10 | number of points in neighborhood |   |
  | radius | double | 0.01 | maximum neighborhood size |   |
  | relative_radius | bool | true | radius is relative to object bbox diagonal. |   |


- `Points/Preprocessing/estimate_normals` : Estimates the normal vector to a point-sampled surface using K nearest neighbors. The computed normals are stored in the  normal  attribute.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | nb_neighbors | unsigned int | 30 | number of nearest neighbors (K). |   |
  | reorient | bool | true | if true, try to enforce coherent normal orientations by propagation over the KNN graph. |   |


- `Points/Preprocessing/estimate_density` : Estimates the density.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | radius | double | 0.005 | estimated density is one over number of points within radius |   |
  | relative_radius | bool | true | radius is relative to object bbox diagonal. |   |
  | attribute | std::string | density | name of the attribute where to store the estimated density |   |




## Reconstruction

- `Points/Reconstruction/reconstruct_surface_SSSR` : Reconstructs a surface from a point set using Simple and Scalable Surface Reconstruction.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | radius | double | 5 | search radius for neighborhoods (in % of bbox diagonal) |   |
  | nb_smoothing_iterations | unsigned int | 1 | number of smoothing iterations | * |
  | nb_neighbors | unsigned int | 30 | number of neighbors for estimating tangent plane | * |


- `Points/Reconstruction/reconstruct_surface_Poisson` : Reconstructs a surface from points and normals using Misha Kahzdan s Screened Poisson Reconstruction.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | reconstruction | OGF::NewMeshGrobName | reconstruction | the name of the reconstructed surface |   |
  | depth | unsigned int | 8 | the depth of the octree, 8 is the default value, use 10 or 11 for highly detailed models |   |


- `Points/Reconstruction/reconstruct_surface_Delaunay2d` : Reconstructs a surface from points using a 2D Delaunay triangulation. Can be used for Digital Elevation Models.




## Sampling

- `Points/Sampling/sample_surface` : Creates a pointset that samples a surface.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | points | OGF::NewMeshGrobName | points | the created pointset |   |
  | copy_normals | bool | false | if set, normals are copied from the surface |   |
  | nb_points | unsigned int | 30000 | number of points |   |
  | Lloyd_iter | unsigned int | 5 | number of Lloyd iterations for CVT. | * |
  | Newton_iter | unsigned int | 30 | number of Newton iterations for CVT. | * |
  | Newton_m | unsigned int | 7 | number of inner Newton iterations for CVT. | * |


- `Points/Sampling/sample_volume` : Creates a pointset that samples a volume.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | points | OGF::NewMeshGrobName | points | the created pointset |   |
  | nb_points | unsigned int | 30000 | number of points |   |
  | Lloyd_iter | unsigned int | 5 | number of Lloyd iterations for CVT. | * |
  | Newton_iter | unsigned int | 30 | number of Newton iterations for CVT. | * |
  | Newton_m | unsigned int | 7 | number of inner Newton iterations for CVT. | * |




## Misc

- `Points/delete_selected_points` : Delete all points marked as selection.


- `Points/create_vertex` : Creates a new vertex at given coordinates.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | x | double | N/A | , y , z the coordinates of the point |   |
  | y | double | N/A | N/A |   |
  | z | double | N/A | N/A |   |
  | selected | bool | false | if true, mark created vertex as selection |   |


