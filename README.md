# miniRT

`miniRT` is a small ray tracer written in C. It reads a scene file with the `.rt` extension and renders the scene in a window with MLX42. You can place spheres, planes, finite cylinders and cones in a scene. Each one can have a solid color, a checker texture or a PNG image texture with bump mapping. The renderer uses point lights, shadows and Phong shading.

The project is split into two parts: a parser that reads and checks the scene file, and a renderer that builds the scene and computes each pixel.

## Build

The project uses `gcc` and MLX42. A prebuilt `libmlx42.a` and `MLX42.h` are in the repo root. MLX42 also needs `glfw`.

Build the executable:

```sh
make
```

Makefile targets:

| Target | Action |
| --- | --- |
| `all` | Build `miniRT` (default) |
| `clean` | Remove object files |
| `fclean` | Remove object files and `miniRT` |
| `re` | Rebuild from scratch |
| `run` | Build and run `miniRT` (with no scene argument) |
| `release` | Build with `-Wall -Wextra -Werror` |
| `debug` | Build with debug symbols |
| `help` | Show the target list |

## Run

```sh
./miniRT <scene.rt>
```

- The file must end with `.rt`.
- Run the program from the repo root, because image paths in scene files are relative to it (for example `textures/wall.png`).
- An MLX42 window opens and shows the rendered scene.
- Press `ESC` to close the window.

Note: `make run` calls `./miniRT` with no argument, so it does not render a scene. Pass the scene path yourself instead.

The output image size is fixed in `MiniRt.h` (`WIDTH 1300`, `HEIGHT 1000`).

## Scene file format

Each line describes one element. Spaces and commas separate fields.

| Element | Format | Meaning |
| --- | --- | --- |
| `A` | `A <brightness> <R,G,B>` | Ambient light (0.0 to 1.0 brightness, color 0 to 255) |
| `C` | `C <x,y,z> <dir_x,dir_y,dir_z> <fov>` | Camera position, view direction, field of view in degrees |
| `L` | `L <x,y,z> <brightness> <R,G,B>` | Point light position, brightness, color |
| `pl` | `pl <x,y,z> <normal_x,normal_y,normal_z> <R,G,B> [texture_type] [path]` | Plane: point, normal, color, optional texture type and image path |
| `sp` | `sp <x,y,z> <diameter> <R,G,B> [texture_type] [path]` | Sphere: center, diameter, color, optional texture type and image path |
| `cy` | `cy <x,y,z> <axis_x,axis_y,axis_z> <diameter> <height> <closed_flag> <R,G,B> [texture_type] [path]` | Cylinder: center, axis, diameter, height, cap flag, color, optional texture type and path |
| `co` | `co <x,y,z> <axis_x,axis_y,axis_z> <min> <max> <angle> <closed_flag> <R,G,B> [texture_type] [path]` | Cone: center, axis, lower and upper bound along the axis, opening angle in degrees, cap flag, color, optional texture type and path |

Rules for the fields:

- The axis and normal vectors must be in the range -1 to 1.
- `closed_flag` is `0` for a closed shape (with caps) and `-1` for an open shape. It applies to `cy` and `co` only.
- `angle` for `co` must be between 0 and 180 degrees.
- Diameter and height must be greater than 0.

Texture types:

- No texture field — solid color only.
- `1` — checker pattern, used as the color texture. Do not add a path after `1`.
- `2` — PNG image loaded from the path after `2`. The path is required. The image is used as a bump map and is also sampled for the color.

Example (`scenes/scene_mandatory.rt`):

```
A 0.2 255,255,255
C 0,4,9 0,-0.3,-1 80
L 0,3,0 0.9 255,255,255
L -4,6,2 0.9 255,255,255
pl  0,0,0   0,1,0     200,200,200 2 textures/wall.png
pl -5,0,0  -1,0,0     200,200,200 2 textures/wall.png
pl  5,0,0   1,0,0     200,200,200 2 textures/wall.png
pl  0,5,0   0,-1,0    200,200,200 2 textures/wall.png
pl  0,0,-5  0,0,1     200,200,200 1
sp -2.8,2,-5 3 255,0,0 2 textures/starts.png
sp 2.8,2,-5 3 255,0,0 2 textures/sun_1.png
cy  0,2,3  0,1,0 2 4  0  200,200,200 1
```

## Project layout

```
.
├── Makefile
├── MiniRt.h                  main header (types and prototypes)
├── MLX42.h                   MLX42 header
├── libmlx42.a                prebuilt MLX42 library
├── scenes/                   example scene files
├── textures/                 example PNG textures
├── fbenalla/
│   ├── get_next_line/        line reader
│   └── miniRT/               scene file parsing, validation and cleanup
├── jbahmida/making_scene/    renderer: math, camera, intersections, lighting, rendering
└── garbage_collector/        tracked allocator (my_malloc.c)
```

## How it works

1. `main` checks the `.rt` extension and opens the scene file.
2. The parser reads the file, validates each line, and builds `t_scene` lists for ambient light, camera, lights, planes, spheres, cylinders and cones.
3. `jassim_mlx` opens the MLX42 window, builds a `t_world`, and creates the camera.
4. `write_pixel` casts one ray per pixel, finds the nearest hit, computes the normal and lighting with shadows, and writes the color to the image.
5. The window stays open until you close it. Then textures, scene data and MLX42 are freed.

## Clean up

`make clean` removes object files. `make fclean` removes object files and `miniRT`.

The code uses a tracked allocator (`alloc` in `my_malloc.c`) and frees all allocations with `alloc(0, true)` on exit.
