<div align="center">
🎡 Lake Side Park

An interactive 2D animated scene built with C++, OpenGL and GLUT

A peaceful park beside a lake, with a turning Ferris wheel, a boat crossing the water, lamp posts that glow when the sky turns grey, and rain that you can switch on and off.

Show Image Show Image Show Image Show Image Show Image

<br> <img src="assets/demo.gif" alt="Lake Side Park animation demo" width="720">

<sub>Ferris wheel spinning, boat moving, then the sky turns overcast: rain starts and the lamps turn golden.</sub>

</div>
📖 About

Lake Side Park is a Computer Graphics course project at American International University–Bangladesh (AIUB). The whole scene is drawn from basic OpenGL primitives (polygons, lines, triangles and parametric circles). Every point was first planned on a coordinate grid in GeoGebra, then moved into code.

The scene reacts to the keyboard and mouse. You can control the Ferris wheel, the boat and the weather while it runs.

📸 Screenshots
☀️ Clear sky	🌧️ Overcast (rain + golden lamps)
Clear sky	Overcast with rain
✨ Features
Scene objects
🌳 Green park field with a sandy park road lined by hedge bushes
🎡 Ferris wheel (Nagordola) with four red-and-blue cabins on a wooden stand
🪑 Park bench with a backrest
💡 Two triple-globe lamp posts
🎄 Four Christmas trees
🚧 Railing separating the park from the lake
🌊 Lake with a wooden boat, deck cabin and wheel covers
🌧️ Rain made of individual animated drops
Animations
Animation	Behaviour
Ferris wheel	Rotates anticlockwise around its hub. Each cabin counter-rotates so it always hangs upright, like a real Ferris wheel
Boat	Glides from left to right across the lake and comes back in from the left edge when it leaves the screen
Rain	Drops spawn at random positions, fall at random speeds, and are removed when they reach the bottom of the lake
Lamp lights	Turn grey in clear weather and golden when the sky is overcast
🎮 Controls
Input	Action
🖱️ Left click	Start the Ferris wheel
🖱️ Right click	Stop the Ferris wheel
<kbd>h</kbd>	Speed up the Ferris wheel
<kbd>l</kbd>	Slow down the Ferris wheel
<kbd>b</kbd>	Start the boat
<kbd>n</kbd>	Stop the boat
<kbd>1</kbd>	Overcast: rain starts, lamps turn golden
<kbd>2</kbd>	Clear: rain stops, lamps turn grey

Note: keyboard controls are lowercase, so keep Caps Lock off.

🛠️ How It Works
Scene layout

The window uses OpenGL's default coordinate system (-1 to 1 on both axes). The scene is split into three horizontal bands:

Region	Corner points	Y range
Park	A(-1, 0.52) · B(1, 0.52) · C(1, 0) · D(-1, 0)	0 → 0.52
Railing	E(-1, 0) · F(-1, -0.1) · G(1, 0) · H(1, -0.1)	-0.1 → 0
Lake	I(-1, -0.1) · J(-1, -0.6) · K(1, -0.1) · L(1, -0.6)	-0.6 → -0.1

The full set of points is in Coordinates/GraphicsProjectCoordinates.ggb, and each vertex in the code has a comment with its GeoGebra label (A5, K12 and so on).

Graphics techniques used
Primitives: GL_POLYGON, GL_LINES and GL_LINE_STRIP for every shape and outline
Circles and arcs: drawn parametrically with x = r·cos(θ) + cx, y = r·sin(θ) + cy using 200 segments (Ferris wheel, lamp globes, boat wheel covers, hedges)
Transformations: glTranslatef + glRotatef inside glPushMatrix / glPopMatrix to rotate the wheel around its hub. Each cabin then gets an opposite rotation around its own hanging point so it stays upright
Timer-based animation: separate glutTimerFunc loops for the boat (25 ms), the Ferris wheel (20 ms) and the rain (10 ms)
Particle system: rain is stored in arrays (up to 10,000 drops). A finished drop is replaced by the last drop in the array, which removes it in O(1)
Double buffering: GLUT_DOUBLE with glutSwapBuffers() for smooth, flicker-free animation
Input handling: glutKeyboardFunc and glutMouseFunc callbacks change the animation state
📂 Project Structure
LakeSidePark/
├── Coordinates/
│   └── GraphicsProjectCoordinates.ggb   # GeoGebra coordinate plan for every shape
├── Proposal/
│   └── Final proposal.pdf               # Project proposal (objects, animations, controls)
└── sorceCode/
    └── lakeSidePark/
        ├── main.cpp                     # Full scene source code
        ├── lakeSidePark.cbp             # Code::Blocks project file
        └── bin/Debug/lakeSidePark.exe   # Prebuilt Windows executable
🚀 Getting Started
Option 1: Code::Blocks (Windows, recommended)
Install Code::Blocks with MinGW and set up freeglut for it.
Clone the repository:
bash
git clone https://github.com/sifatalmuqtadir/LakeSidePark.git
Open sorceCode/lakeSidePark/lakeSidePark.cbp in Code::Blocks.
Click Build and Run (<kbd>F9</kbd>).

The project already links freeglut, opengl32, glu32, winmm and gdi32. It expects MinGW at C:/Program Files/CodeBlocks/MinGW/. If yours is somewhere else, change the paths under Project → Build options.

Option 2: Command line (MinGW)
bash
cd sorceCode/lakeSidePark
g++ main.cpp -o lakeSidePark -lfreeglut -lopengl32 -lglu32
./lakeSidePark
Option 3: Linux

Remove the #include <windows.h> line from main.cpp, then:

bash
sudo apt install freeglut3-dev
g++ main.cpp -o lakeSidePark -lglut -lGLU -lGL
./lakeSidePark

Running the prebuilt .exe: it needs freeglut.dll. Place the DLL in the same folder as lakeSidePark.exe (or anywhere on your PATH).

👥 Team
Name	Student ID
Sifat Al Muqtadir	23-50146-1
Md. Main Uddin Noyon	23-51068-1
Mahbub Alam Tanim	23-50143-1
<div align="center">

Made with ❤️ and OpenGL at AIUB · Department of Computer Science & Engineering

</div>
