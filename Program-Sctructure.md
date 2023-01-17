## Element Types
### 3D Elements
- #### Point
  - A point in 3D space, consists of three coordinates:
    - x_co
    - y_co
    - z_co
  - ##### Typedef
      ```c
      typedef struct s_point
      {
         double  x_co;
         double  y_co;
         double  z_co;
      }          t_point
      ```
- #### Direction
- #### Vector
- #### Ray
- #### Plane
- #### Sphere
- #### Cylinder
### Scene Elements
- #### Camera
- #### Pixel
- #### Screen
- #### Ambient Light
- #### () Light
### Graphics Elements
- #### Intersection
## Element Creation
- #### `element_create(void)`
  - Every element has a basic creation function. This initialises an empty element type, to be filled by individually assigning each of the element's properties.
- #### `element_copy(t_element element)`
   - Every element has a copy function. This copies the properties from another element of the same type, to avoid cross-pointing and unintentional deletion.
- #### `element_ingredients(t_type ingredient1, t_type ingredient2, ...)`
  - Elements are created according to their properties. These properties require "ingredients", or quantities, in order to be determined. These can be coordinates, magnitudes, directions, components, etc.
  - ##### Examples
    - `point_coords(x_co, y_co, z_co)`
    - `point_point_vector(start, vector)`
    - `direction_components(x_comp, y_comp, z_comp)`
    - `direction_two_points(start, end)`
    - `direction_vector(vector)`
    - `vector_scale_direction(scalar, direction)`
    - `vector_two_points(start, end)`
    - `vector_mag_dir(magnitude, direction)`
    - `ray_start_dir(start, direction)`
    - `ray_start_vector(start, vector)`
    - `ray_two_points(start, end)`
    - `plane_point_normal_dir(point, direction normal)`
    - `plane_point_normal_vec(point, vector normal)`
    - `sphere_col_centre_radius(colour, centre, radius)`
    - `cylinder_centre_orient_radius_height(centre, direction orientation, radius, height)`
## Program Data Structure

- ### Object Linked List
