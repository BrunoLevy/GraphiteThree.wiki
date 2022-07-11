# Mesh commands

## Mesh

- `Mesh/display_statistics` : displays some statistics about the current mesh.


- `Mesh/display_topology` : computes and displays some topological invariants.


- `Mesh/copy` : Copies a mesh.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | name | std::string | N/A | name of the newly created mesh. |   |
  | edges | bool | true | copy edges. |   |
  | facets | bool | true | copy facets. |   |
  | cells | bool | true | copy cells. |   |
  | attributes | bool | true | copy attributes. |   |
  | kill_isolated_vx | bool | false | if true, vertices that are no longer connected to anything are discarded. |   |


- `Mesh/remove_mesh_elements` : Remove mesh elements.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | vertices | bool | false | if set, removes everything ! |   |
  | edges | bool | false | remove all mesh edges. |   |
  | facets | bool | false | remove all mesh facets. |   |
  | cells | bool | false | remove all mesh cells. |   |
  | kill_isolated_vx | bool | false | if true, vertices. that are no longer connected to anything are discarded. |   |


- `Mesh/remove_isolated_vertices` : Remove isolated vertices.


- `Mesh/normalize_mesh` : Scales and translates a mesh to fit within a sphere.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | Cx | double | 0 | x coordinate of the center. |   |
  | Cy | double | 0 | y coordinate of the center. |   |
  | Cz | double | 0 | z coordinate of the center. |   |
  | radius | double | 1 | radius of the bounding sphere. |   |


- `Mesh/normalize_mesh_box` : Scales and translates a mesh to fit within a box.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | xmin | double | 0 | , ymin , zmin, xmax , ymax, zmax extent of the box. |   |
  | ymin | double | 0 | N/A |   |
  | zmin | double | 0 | N/A |   |
  | xmax | double | 1 | N/A |   |
  | ymax | double | 1 | N/A |   |
  | zmax | double | 1 | N/A |   |
  | uniform | bool | true | if true, coordinates are scaled uniformly, else they are scaled to fit the box exactly. |   |




## vertices

- `Mesh/selection/vertices/select_all_vertices` : Selects all the vertices of the mesh.


- `Mesh/selection/vertices/unselect_all_vertices` : Unselect all the vertices of the mesh.


- `Mesh/selection/vertices/invert_vertices_selection` : Inverts vertices selection.


- `Mesh/selection/vertices/select_vertices_on_surface_border` : Selects all the vertices on the border of a surface.


- `Mesh/selection/vertices/unselect_vertices_on_surface_border` : Unselects all the vertices on the border of a surface.


- `Mesh/selection/vertices/delete_selected_vertices` : Deletes the selected vertices

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | remove_isolated | bool | true | if set, remove isolated vertices. |   |


- `Mesh/selection/vertices/select_duplicated_vertices` : Selects all the vertices that are duplicated in a mesh.

  | arg name | type | default value | description | advanced | 
  |----------|------|---------------|-------------|----------| 
  | tolerance | double | 0 | maximum distance for considering that two vertices are duplicated. |   |


