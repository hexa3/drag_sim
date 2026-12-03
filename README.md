# drag_sim

a cube falls through the atmosphere and u watch drag fight gravity, live, in OpenGL. one C++ file

**[writeup](https://sheheryar.xyz/drag-sim/)** · [the code (one file)](Drag.cpp) · [all my projects](https://sheheryar.xyz/projects)

<img src="docs/terminal-velocity.png" width="900" alt="Two plots of speed over 60 seconds for a falling cube: in the troposphere it levels off at 41 m/s, in the stratosphere at 153 m/s, and in the mesosphere it keeps speeding up almost like there is no air">

*the real physics from [`Drag.cpp`](Drag.cpp)s `Sim` struct, run for 60 s in three of the layers. in the troposphere the cube tops out at 41 m/s, in the stratosphere at 153 m/s, and in the mesosphere theres so little air it just keeps going*

## What is it?

pick a layer of the atmosphere, drop a cube, and watch. the cube spins and glows, the HUD shows the time, position, speed, drag force and acceleration live, and a little graph tracks the speed as it climbs towards terminal velocity. press G for the full results graph.

the physics is just quadratic drag:

$$
F_d = \tfrac{1}{2}\,\rho\,C_d\,A\,v\,|v| \qquad a = g - \frac{F_d}{m}
$$

and terminal velocity is where those cancel out:

$$
v_t = \sqrt{\frac{2 m g}{\rho C_d A}}
$$

the default cube is 10 kg, 0.3 m on a side, with C<sub>d</sub> = 1.05. the only thing that changes between layers is the air density ρ, and look how much that one number does.

## Features

- real-time 3D cube with phong-ish shading and a glow
- HUD with live stats and a mini graph of the recent speed
- a full results graph view
- 5 atmosphere layers: troposphere (ρ = 1.225 kg/m³), stratosphere (0.089), mesosphere (0.001), thermosphere (10⁻⁷) and exosphere (10⁻¹²). in the last two its basically free fall
- a particle trail, and its own 5x7 pixel font so it doesnt need a font library
- fixed 1/240 s physics step, so it runs the same no matter ur frame rate

## Controls

| key | what it does |
|---|---|
| ↑ / ↓ | pick a layer (on the menu) |
| Enter | drop the cube |
| Space | pause / resume |
| R | reset |
| G | results graph |
| Esc | back to the menu |
| Q | quit |

## Building it

u need [GLFW](https://www.glfw.org/), [GLEW](https://glew.sourceforge.net/), [GLM](https://github.com/g-truc/glm), a C++17 compiler and a GPU that does OpenGL 3.3.

**Linux (Debian / Ubuntu)**

```bash
sudo apt install build-essential libgl1-mesa-dev libglu1-mesa-dev libglew-dev libglfw3-dev libglm-dev
g++ -O2 -std=c++17 Drag.cpp -lGL -lGLEW -lglfw -o drag_sim
./drag_sim
```

**macOS ([Homebrew](https://brew.sh/))**

```bash
brew install glew glfw glm
g++ -O2 -std=c++17 Drag.cpp -lGLEW -lglfw -framework OpenGL -o drag_sim
./drag_sim
```

**Windows ([MSYS2](https://www.msys2.org/) MinGW64 shell)**

```bash
pacman -Syu
pacman -S mingw-w64-x86_64-toolchain mingw-w64-x86_64-glew mingw-w64-x86_64-glfw mingw-w64-x86_64-glm
g++ -O2 -std=c++17 Drag.cpp -lglew32 -lglfw3 -lopengl32 -lgdi32 -o drag_sim.exe
./drag_sim.exe
```

**CMake**

```cmake
cmake_minimum_required(VERSION 3.10)
project(DragSim)
add_executable(drag_sim Drag.cpp)
target_link_libraries(drag_sim PRIVATE GLEW::GLEW glfw OpenGL::GL)
```

## How the code is laid out

its one file on purpose, so u can read how the sim, the rendering and the UI fit together top to bottom.

| piece | what it does |
|---|---|
| `LAYERS` | the 5 atmosphere layers: name, density and sky colour |
| `Sim` | the physics: `step(dt)`, `reset()`, `terminalV()`, plus the speed history for the graph |
| `TextRenderer` | the 5x7 bitmap font, drawn as quads |
| `FlatRenderer` | 2D lines and rectangles for the HUD, graphs and panels |
| `App` | OpenGL setup, the cube, shaders, input, and the menu / sim / graph screens |

the integrator is semi-implicit Euler (speed first, then position with the new speed) at a fixed 1/240 s step:

$$
v_{t+\Delta t} = v_t + a\,\Delta t,\qquad x_{t+\Delta t} = x_t + v_{t+\Delta t}\,\Delta t
$$

## Troubleshooting

- **black window**: make sure ur GPU driver does OpenGL 3.3 core
- **link errors**: check the `-lGL -lGLEW -lglfw` flags (or the Windows ones) and that the dev packages are installed
- **slow**: its the rendering, not the physics. the physics is cheap

## Acknowledgments

inspired by kavans "Simulating Atoms in C++", a tiny physics sim shown live in a minimal OpenGL window. uses [GLFW](https://www.glfw.org/), [GLEW](https://glew.sourceforge.net/) and [GLM](https://github.com/g-truc/glm).

## License

[MIT](LICENSE)

## Contact

if u have any questions [email me](mailto:hello@sheheryar.xyz) :)

---

[home](https://sheheryar.xyz) · [all projects](https://sheheryar.xyz/projects) · [repository](https://github.com/hexa3/drag_sim)
