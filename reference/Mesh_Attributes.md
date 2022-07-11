# Attributes commands

## Attributes

- `Attributes/delete_attribute` : Deletes an attribute.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | name | std::string | N/A | the name of the attribute, for instance  vertices.distance |   |




## Vertices

- `Attributes/Vertices/compute_vertices_id` : Stores the vertices ids in an attribute.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | attribute | std::string | id | the name of the vertex attribute |   |


- `Attributes/Vertices/compute_distance_to_surface` : Computes the distance between each vertex and a surface.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | surface | OGF::MeshGrobName | N/A | the surface |   |
  | attribute | std::string | distance | the name of the vertex attribute |   |


- `Attributes/Vertices/compute_local_feature_size` : Computes the distance to an approximation of the medial axis of a surface.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | surface | OGF::MeshGrobName | N/A | a pointset that samples the surface |   |
  | attribute | std::string | lfs | the name of the vertex attribute |   |


- `Attributes/Vertices/compute_ambient_occlusion` : Computes per-vertex ambient occlusion.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | attribute | std::string | AO | the name of the vertex attribute |   |
  | nb_rays_per_vertex | unsigned int | 100 | number of rays used to sample directions. The higher, the more precise. |   |
  | nb_smoothing_iterations | unsigned int | 2 | blur the result a little bit to hide sampling noise |   |




## Edges

- `Attributes/Edges/compute_edges_id` : Stores the edges ids in an attribute.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | attribute | std::string | id | the name of the edge attribute |   |




## Facets

- `Attributes/Facets/compute_facets_id` : Stores the facets ids in an attribute.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | attribute | std::string | id | the name of the facet attribute |   |


- `Attributes/Facets/compute_facets_visibility` : Computes facets visibility from random views.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | nb_views | unsigned int | 1000 | number of views |   |
  | dual_sided | bool | true | if true, facets seen as backfacing count as negative. |   |




## Cells

- `Attributes/Cells/compute_cells_id` : Stores the cells ids in an attribute.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | attribute | std::string | id | the name of the cell attribute |   |




## Misc

- `Attributes/copy_texture_colors` : Copies colors from a textured surface.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | surface | OGF::MeshGrobName | N/A | the surface mesh |   |
  | texture | OGF::ImageFileName | N/A | the texture image file |   |
  | copy_tex_coords | bool | false | if true, copy tex coords in an additional attribute |   |


