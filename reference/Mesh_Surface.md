# Surface commands

## Repair

- `Surface/Repair/repair_surface` : Tentatively fixes some defects in a surface

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | epsilon | double | 1e-06 | Tolerance for merging vertices, in % of bbox diagonal. |   |
  | min_comp_area | double | 0.03 | Minimum area of a connected component, in % of surface area |   |
  | max_hole_area | double | 0.001 | Maximum area of holes to be filled, in % of surface area. |   |
  | max_hole_edges | double | 2000 | Maximum number of edges in each hole to be filled. |   |
  | max_degree3_dist | double | 0 | Maximum distance for removing degree 3 vertices, in % of bbox diagonal. |   |
  | remove_intersections | bool | false | Tentatively remove self-intersections. |   |


- `Surface/Repair/merge_vertices` : Merges vertices that are at the same location or within tolerance

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | epsilon | double | 1e-06 | Tolerance for merging vertices, in % of bbox diagonal. |   |


- `Surface/Repair/expand_border` : Preprocessing for remesh_feature_sensitive

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | margin | double | 0.05 | margin to be added to borders, in % of bbox diagonal. |   |


- `Surface/Repair/fill_holes` : Fills the holes of the surface.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | max_nb_vertices | unsigned int | 0 | maximum number of vertices around a hole. |   |


- `Surface/Repair/fix_facets_orientation` : Fixes facets orientation based on computed visibility.


- `Surface/Repair/remove_invisible_facets` : Removes all facets that have visibility smaller than a given threshold.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | min_visibility | double | 0.005 | minimum visibility to keep a facet |   |




## Remesh

- `Surface/Remesh/remesh_smooth` : Remeshes a (smooth) surface.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | remesh_name | OGF::NewMeshGrobName | remesh | name of the generated surface mesh. |   |
  | nb_points | unsigned int | 30000 | desired number of points in the generated mesh. |   |
  | tri_shape_adapt | double | 1 | adapt triangle shapes (0.0 means no shape adapation, 1.0 for moderate shape adaptation, ...) |   |
  | tri_size_adapt | double | 0 | adapt triangle sizes (0.0 means no size adaptation, 1.0 for moderate size adaptation, ...) |   |
  | normal_iter | unsigned int | 3 | number of normal smoothing iterations (if anisotropy is non-zero). | * |
  | Lloyd_iter | unsigned int | 5 | number of Lloyd iterations for CVT. | * |
  | Newton_iter | unsigned int | 30 | number of Newton iterations for CVT. | * |
  | Newton_m | unsigned int | 7 | number of inner Newton iterations for CVT. | * |
  | LFS_samples | unsigned int | 10000 | number of samples. used to compute gradation. | * |


- `Surface/Remesh/remesh_feature_sensitive` : Remeshes a surface that has sharp features.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | surface_name | OGF::NewMeshGrobName | remesh | name of the generated mesh. |   |
  | nb_points | unsigned int | 30000 | desired number of points in the generated mesh. |   |
  | refine | bool | false | refine border in order to lower Haussdorff distance. |   |
  | max_dist | double | 0.5 | maximum distance to reference, as a fraction of generated mesh average edge length. |   |
  | normal_anisotropy | double | 5 | determines how sharp features are taken into account. | * |
  | nb_Lloyd_iter | unsigned int | 5 | number of Lloyd iterations for CVT. | * |
  | nb_Newton_iter | unsigned int | 30 | number of Newton iterations for CVT. | * |
  | nb_LpCVT_iter | unsigned int | 10 | number of feature-sensitive iterations. | * |
  | Newton_m | unsigned int | 7 | number of inner Newton iterations for CVT. | * |
  | RVC_centroids | bool | false | use centroids of restricted Voronoi cells. | * |


- `Surface/Remesh/remesh_quad_dominant` : Generates a quad-dominant mesh

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | surface_name | OGF::NewMeshGrobName | remesh | name of the generated mesh. |   |
  | rel_edge_len | double | 1 | relative edge length. |   |
  | sharp_features | bool | true | true for CAD mesh, false otherwise |   |
  | optimize_parity | bool | false | tentatively optimize parity. |   |
  | max_scaling_corr | double | 1 | maximum scaling correction (use 1.0 to disable). |   |


- `Surface/Remesh/decimate` : Simplifies a surface using vertex clustering.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | nb_bins | unsigned int | 100 | the higher, the more detailed mesh. |   |
  | remove_deg3_vrtx | bool | true | if true, remove degree 3 vertices |   |
  | keep_borders | bool | true | if true, do not decimate vertices on the border |   |
  | repair | bool | true | if true, repairs the mesh to remove non-manifold edges and borders |   |




## Boolean operations (experimental)

- `Surface/Boolean operations (experimental)/compute_union` : Computes the union between two meshes.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | other | OGF::MeshGrobName | N/A | name of the other mesh |   |
  | result | OGF::NewMeshGrobName | result | name of the result mesh |   |
  | pre_process | bool | false | triangulate, inputs, remove small edges, make sure there is no intersection |   |
  | post_process | bool | true | triangulate result, remove small edges, make sure there is no intersection |   |


- `Surface/Boolean operations (experimental)/compute_intersection` : Computes the intersection between two meshes.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | other | OGF::MeshGrobName | N/A | name of the other mesh |   |
  | result | OGF::NewMeshGrobName | result | name of the result mesh |   |
  | pre_process | bool | false | triangulate, inputs, remove small edges, make sure there is no intersection |   |
  | post_process | bool | true | triangulate result, remove small edges, make sure there is no intersection |   |


- `Surface/Boolean operations (experimental)/compute_difference` : Computes the difference between two meshes.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | other | OGF::MeshGrobName | N/A | name of the other mesh |   |
  | result | OGF::NewMeshGrobName | result | name of the result mesh |   |
  | pre_process | bool | false | triangulate, inputs, remove small edges, make sure there is no intersection |   |
  | post_process | bool | true | triangulate result, remove small edges, make sure there is no intersection |   |




## Misc

- `Surface/project_on_surface` : Projects a mesh onto a surface

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | surface | OGF::MeshGrobName | N/A | the name of the surface |   |




## Subdivision

- `Surface/Subdivision/split_triangles` : Splits all the triangles of a simplicial mesh into four triangles.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | nb_times | unsigned int | 1 | number of times the triangles are split. |   |


- `Surface/Subdivision/split_quads` : Splits all the facets of a mesh into quads.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | nb_times | unsigned int | 1 | number of times the facets are split. |   |


- `Surface/Subdivision/split_catmull_clark` : Splits all the facets of a mesh into quads using Catmull-Clark subdivision.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | nb_times | unsigned int | 1 | number of times the facets are split. |   |


- `Surface/Subdivision/tessellate_facets` : Subdivides the facets until they have less than the specified number of vertices.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | max_vertices_per_facet | unsigned int | 4 | N/A |   |


- `Surface/Subdivision/triangulate` : Triangulates all the facets.


- `Surface/Subdivision/triangulate_center_vertex` : Triangulates all the facets by inserting a vertex in the center of each facet.




## Misc

- `Surface/smooth` : Smooths the mesh by optimizing the vertices that are not selected. Selected vertices are locked.




## Atlas

- `Surface/Atlas/make_texture_atlas` : Computes texture coordinates of a surface.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | unglue_sharp_edges | bool | true | if true, ungle edegs with angle larger than threshold |   |
  | sharp_angles_threshold | double | 45 | if the angle between the normals of two adjacent facets is larger than this threshold then the edge will be a chart boundary. |   |
  | param | GEO::ChartParameterizer | PARAM_ABF | the algorithm used for parameterizing the charts. use ABF for best quality, or LSCM for faster result. |   |
  | pack | GEO::ChartPacker | PACK_TETRIS | one of PACK_TETRIS, PACK_XATLAS |   |
  | verbose | bool | false | if true, display statistics during atlas generation. |   |


- `Surface/Atlas/pack_texture_space` : Packs charts in texture space

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | pack | GEO::ChartPacker | PACK_TETRIS | one of PACK_TETRIS, PACK_XATLAS |   |


- `Surface/Atlas/parameterize_chart` : Computes texture coordinates of a single unfoldable surface.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | attribute | std::string | tex_coord | the name of the attribute that will store texture coordinates. |   |
  | param | GEO::ChartParameterizer | PARAM_LSCM | one of LSCM, SpectralLSCM, ABFplusplus. |   |
  | verbose | bool | false | if true, display statistics during atlas generation. |   |


- `Surface/Atlas/bake_normals` : Bakes normals from a surface to the texture atlas.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | surface | OGF::MeshGrobName | N/A | the name of the mesh with normals to be baked. can be the current mesh or another one with higher-resolution normals. |   |
  | size | unsigned int | 1024 | pixel-size of the generated normal map. |   |
  | image | OGF::NewImageFileName | normals.png | filename of the generated normal map. |   |
  | nb_dilate | unsigned int | 2 | number of dilations |   |
  | tex_coord | std::string | tex_coord | the name of the facet corner attribute that stores texture coordinates. |   |


- `Surface/Atlas/bake_colors` : Bakes normals from a surface to the texture atlas.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | surface | OGF::MeshGrobName | N/A | the name of the mesh with colors to be baked. can be the current mesh or another one with higher-resolution. |   |
  | color | std::string | color | the name of the attribute with the colors to be baked. |   |
  | size | unsigned int | 1024 | pixel-size of the generated normal map. |   |
  | image | OGF::NewImageFileName | colors.png | filename of the generated normal map. |   |
  | nb_dilate | unsigned int | 2 | number of dilations |   |
  | attribute | std::string | tex_coord | the name of the facet corner attribute that stores texture coordinates. |   |




## Misc

- `Surface/project_vertices_on_surface` : Projects the vertices of a mesh onto a surface.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | surface | OGF::MeshGrobName | N/A | N/A |   |




## Shapes

- `Surface/Shapes/create_square` : Creates a new square in the current mesh.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | x1 | double | 0 | N/A |   |
  | y1 | double | 0 | N/A |   |
  | z1 | double | 0 | N/A |   |
  | x2 | double | 1 | N/A |   |
  | y2 | double | 0 | N/A |   |
  | z2 | double | 0 | N/A |   |
  | x3 | double | 1 | N/A |   |
  | y3 | double | 1 | N/A |   |
  | z3 | double | 0 | N/A |   |
  | x4 | double | 0 | N/A |   |
  | y4 | double | 1 | N/A |   |
  | z4 | double | 0 | N/A |   |


- `Surface/Shapes/create_cube` : Creates a new cube in the current mesh.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | x1 | double | 0 | N/A |   |
  | y1 | double | 0 | N/A |   |
  | z1 | double | 0 | N/A |   |
  | x2 | double | 1 | N/A |   |
  | y2 | double | 1 | N/A |   |
  | z2 | double | 1 | N/A |   |


- `Surface/Shapes/create_cylinder` : Creates a new cylinder in the current mesh.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | center | GEO::vec3 | 0 0 0 | N/A |   |
  | X_axis | GEO::vec3 | 0.25 0 0 | N/A |   |
  | Y_axis | GEO::vec3 | 0 0.25 0 | N/A |   |
  | Z_axis | GEO::vec3 | 0 0 1 | N/A |   |
  | precision | unsigned int | 10 | N/A |   |


- `Surface/Shapes/create_icosahedron` : Creates a new icosahedron in the current mesh.


- `Surface/Shapes/create_sphere` : Creates a mesh that approximates a sphere.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | precision | unsigned int | 4 | number of time the initial icosahedron is split (there are 20*4^precision triangles in the final mesh) |   |
  | radius | double | 1 | N/A |   |
  | center | GEO::vec3 | 0 0 0 | N/A |   |


- `Surface/Shapes/create_ngon` : Creates a new ngon in the current mesh.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | center | GEO::vec3 | 0 0 0 | N/A |   |
  | R | double | 1 | N/A |   |
  | nb_edges | unsigned int | 6 | N/A |   |
  | triangulate | bool | true | N/A |   |


- `Surface/Shapes/create_from_bounding_box` : Creates a surfacic mesh from the bounding box of an object.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | grob | OGF::GrobName | N/A | the object |   |
  | nb_split | unsigned int | 0 | the number of times the facets of the bounding box should be split into smaller quads. |   |




## Spectral

- `Surface/Spectral/compute_manifold_harmonics` : Computes manifold harmonics (Laplacien eigenfunctions)

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | nb_eigens | unsigned int | 30 | number of eigenfunctions to compute |   |
  | discretization | GEO::LaplaceBeltramiDiscretization | FEM_P1_LUMPED | discretization of the Laplace Beltrami operator |   |
  | attribute | std::string | eigen | name of the attribute used to store the eigenvectors |   |
  | shift | double | 0 | eigen shift applied to explore a certain part of the spectrum. |   |
  | nb_eigens_per_band | unsigned int | 0 | if non-zero, use band-by-band computation. |   |
  | print_spectrum | bool | false | if true, prints eigenvalue to the terminal. |   |


