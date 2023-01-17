## Program Data Structure
### Typedef
```c
typedef struct s_obj
{
	t_element	elem;
	t_point		*point;
	t_direction	*direction;
	t_vector	*vector;
	t_ray		*ray;
	t_camera	*camera;
	t_screen	*screen;
	t_plane		*plane;
	t_sphere	*sphere;
	t_cylinder	*cylinder;
	t_obj		*prev;
	t_obj		*next;
}			t_obj;
```
### Object Linked List
  - #### Object Typedef
  - #### Object creation
    - Any element can be assigned to an object. This object contains an identifier for element type, and a pointer to that type of element. Thus, any object can point to a member (element) of the type it contains.
  - #### Object deletion
    - Because an object contains a pointer to the element it contains, it can be freed by freeing that pointer, and then freeing itself.
    - `free_object(object)`
      ```c
      void free_object(t_obj object)
      {
        if (object->elem == EMPTY
        {
          free(object);
          return ;
        }
        if (object->elem == POINT)
          free_point(object->point);
        if (object->elem == DIRECTION)
          free_direction(object->direction);
        if (object->elem == VECTOR)
          free_vector(object->vector);
        if (object->elem == RAY)
          free_ray(object->ray);
        if (object->elem == CAMERA)
          free_camera(object->camera);
        if (object->elem == SCREEN)
          free_screen(object->screen);
        if (object->elem == PLANE)
          free_plane(object->plane);
        if (object->elem == SPHERE)
          free_sphere(object->sphere);
        if (object->elem == CYLINDER)
          free_cylinder(object->cylinder);
        free_object(object);
      }
      ```
### Program Data Structure deletion
The program data can be freed in a single function, thanks to the object linked lists that make it up.