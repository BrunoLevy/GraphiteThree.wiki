# Volume commands

## Volume

- `Volume/tet_meshing` : Fills a closed surface mesh with tetrahedra, using tetgen.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | preprocess | bool | true | Tentatively fix degeneracies in the input mesh |   |
  | refine | bool | true | Create additional vertices to improve quality. |   |
  | quality | double | 1 | 1.0 for high quality, 5.0 for low quality. |   |
  | verbose | bool | false | enables tetgen statistics and messages. |   |
  | keep_regions | bool | false | N/A |   |


- `Volume/hex_dominant_meshing` : Fills a closed mesh with hexaedra (+other cells).

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | hexdom_name | OGF::NewMeshGrobName | hexes | name of the generated mesh. |   |
  | nb_points | unsigned int | 30000 | desired number of points in the generated mesh. |   |
  | prisms | bool | true | generate prisms. |   |
  | pyramids | bool | true | generate pyramids. |   |
  | border_refine | bool | false | refine border in order to lower Haussdorff distance. |   |
  | border_max_dist | double | 0.2 | maximum distance to reference, as a fraction of input mesh average edge length (TODO: check). |   |
  | min_normal_cos | double | 0.5 | minimum angle cosine between two triangular faces merged into an hex face. | * |
  | max_corner_cos | double | 0.6 | maximum angle cosine at a quad corner. | * |


- `Volume/Voronoi_meshing` : Generates a Voronoi mesh from a volume and points.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | voronoi | OGF::NewMeshGrobName | voronoi | name of the generated Voronoi mesh |   |
  | nb_cells | unsigned int | 1000 | number of Voronoi cells to generate |   |
  | simplification | OGF::MeshGrobVolumeCommands::VoronoiSimplification | simplify_tet_voro | specifies how cells and faces should be simplified |   |
  | angle_threshold | double | 0.001 | (in degrees) simplify boundary edges whenever their facets have normal angle smaller than threshold |   |
  | shrink | double | 0 | optional shrink factor for displaying cells |   |
  | points | OGF::NewMeshGrobName |  | optional name of the pointset used to compute the Voronoi diagram | * |
  | exact | bool | true | if true, all intersection perdicates are evaluated with exact arithmetics and symbolic perturbations | * |
  | tessellate_non_convex | bool | false | N/A |   |
  | generate_ids | bool | true | if true, generate ids in attributes. Necessary to output OVM files. | * |
  | medial_axis | bool | false | if true, generate an approximation of the medial axis (by removing facets from the computed mesh). | * |


- `Volume/volume_mesh_statistics` : Computes and displays various statistics for a hex-dominant mesh.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | save_histo | bool | false | if true, save dihedral and facet angle histograms |   |
  | nb_bins | unsigned int | 100 | number of bins in the computed histograms |   |




## Advanced

- `Volume/Advanced/tet_meshing_with_points` : Creates a tetrahedral mesh from a closed surface mesh and a pointset, using tetgen. Initial closed surface is remeshed.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | points | OGF::MeshGrobName | N/A | a pointset that will be inserted into the generated tetrahedral mesh |   |
  | tetrahedra | OGF::NewMeshGrobName | tetrahedra | the name of the generated tetrahedralized mesh |   |
  | refine_surface | bool | false | if true, insert vertices until distance to |   |
  | max_distance | double | 0.2 | maximum distance to original surface, as a proportion of average edge length of original surface |   |


- `Volume/Advanced/tet2hex` : Converts a tetrahedral mesh into a hexahedral dominant mesh by merging tetrahedra

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | hexdom_name | OGF::NewMeshGrobName | hexes | name of the generated mesh. |   |
  | prisms | bool | true | generate prisms. |   |
  | pyramids | bool | true | generate pyramids. |   |
  | min_normal_cos | double | 0.5 | minimum angle cosine between two triangular faces merged into an hex face. | * |
  | max_corner_cos | double | 0.6 | maximum angle cosine at a quad corner. | * |


- `Volume/Advanced/remesh_tetrahedra` : Extracts the boundary of the zone with tetrahedral cells and remeshes it using Tetgen.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | quality | double | 0.5 | 1.0 for high quality, 5.0 for low quality. |   |




## Misc

- `Volume/display_volume` : Displays the volume of a mesh.


- `Volume/compute_borders` : Copies the border of the volume into the surfacic part of the mesh.


