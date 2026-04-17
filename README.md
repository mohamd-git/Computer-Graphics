# TCG6223 Computer Graphics — Blind Box Battle Arena

A 3D OpenGL-based arcade-style combat arena built in C++ utilizing GLUT. Two distinct procedural characters—a sword-wielding Ghost and an explosive Slime—face off in a magically generated voxel-inspired environment.

## ✨ Features
- **Custom Voxel Rendering:** All characters, environments, and magical effects are procedurally rendered using raw OpenGL primitives (e.g., `glutSolidCube`).
- **Frame-Rate Independent Physics:** Everything is scaled by authentic real-time `deltaTime` logic utilizing `glutGet(GLUT_ELAPSED_TIME)`, making mechanics clean and predictable regardless of system power. 
- **Billboard HUD UI:** Implements adaptive health bars that seamlessly calculate the active inverse `GL_MODELVIEW_MATRIX` to billboard straight toward the active camera orientation.
- **Dynamic Particle Systems:** Sparks, weapon trails, sword swooshes, shadow-swipes, slime-bombs, and magical environment embers are dynamically generated and swept from memory using delta-timed lifetimes.
- **Dynamic Lighting Engine:** Generates active diffuse and specular lighting based on a cycle.

## 🎮 Characters & Controls

### **Camera & System**
- **W / A / S / D / Q / E**: Move Camera Position (X, Y, Z coordinates).
- **Press 5**: Reset the battle instantly.
- **Press 0**: Pause/Resume the game.
- **ESC**: Quit Application.

### **The Ghost**
A swift melee combatant focused on high mobility and close-quarters strikes.
* **Movement:** Auto-tracks toward the slime during active combat sequences.
* **Abilities:**
   * Sword Attack (`attackDamage=15`, range=3.5f)
   * Shadow Dash
   * Shield Block
   * Invisibility (stealth mechanics)

### **The Slime**
A resilient, bouncing elemental that specializes in explosive ranged combat.
* **Movement:** Uses continuous smooth-arcs and specialized bounce-dodges.
* **Abilities:**
   * Explosive Slime Bombs (calculated using ballistic trajectory)
   * Hardened Shield
   * High Bounce Dodge 

## 🏗️ Build Instructions

This project requires standard C++ compilers and OpenGL libraries. It is pre-configured to be built utilizing **Code::Blocks** via the included `.cbp` file.

**Prerequisites:**
* Windows (or MinGW)
* OpenGL, GLU, and FreeGLUT binaries installed in your compiler path. 

**Steps:**
1. Open `Program 1A-Ninja/testing.cbp` with Code::Blocks.
2. Ensure your Compiler setup (Settings -> Compiler -> Search Directories) points to your active `GL/glut.h` libraries.
3. Build & Run (F9). 

### 🖥️ Building with Visual Studio (Community/Pro)
1. Create a new **Empty C++ Project**.
2. Add all `*.cpp` and `*.hpp` files from the `src/` directory to the project.
3. Right-click Project -> **Properties**:
   * **C/C++ -> General -> Additional Include Directories**: Add the path to your FreeGLUT `include` folder.
   * **Linker -> General -> Additional Library Directories**: Add the path to your FreeGLUT `lib` folder.
   * **Linker -> Input -> Additional Dependencies**: Add `opengl32.lib; glu32.lib; freeglut.lib;`
4. Copy `glut32.dll` (or `freeglut.dll`) into your project's output folder (e.g., `x64/Debug/`).
5. Build and Run (F5).

### 💻 Building with Visual Studio Code (VS Code)
If you are using VS Code with MinGW/GCC:
1. Ensure the **C/C++ Extension** is installed.
2. Ensure MinGW is in your system `PATH` and has OpenGL/FreeGLUT installed.
3. Open a terminal in the project root and run:
   ```bash
   g++ -o game.exe src/main.cpp src/Ghost.cpp src/Slime.cpp src/Environment.cpp -lfreeglut -lglu32 -lopengl32
   ```
4. Ensure the `glut32.dll` (found in the `external/` folder) is in the same directory as your compiled `game.exe`.
5. Run the game:
   ```bash
   ./game.exe
   ```
