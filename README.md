# UrbanForge
3D City Modelling Simulator
Design. Build. Visualize.

UrbanForge is a browser-based 3D city modelling simulator that provides
an interactive workspace for creating and visualizing urban layouts. It
combines a web application interface with a Three.js-powered 3D
environment, allowing users to load 3D assets and arrange them within a
city scene.
Overview
UrbanForge is designed to make 3D city construction more accessible
through a web-based interface. Instead of relying entirely on complex
desktop modelling software, users can work with 3D objects inside an
interactive browser workspace.

The project brings together: - A web interface for navigating the
application. - A Three.js scene for real-time 3D rendering. - 3D model
loading and asset management. - Object selection and transformation
controls. - A Node.js and Express backend for application routes and
server-side functionality.
Features
3D City-Building Workspace
- Interactive 3D environment powered by Three.js.
- Ground plane and grid-based workspace.
- Camera navigation using OrbitControls.
- 3D model integration using GLTFLoader.
Object Interaction
- Select objects in the 3D scene using raycasting.
- Move, rotate, and scale selected objects using TransformControls.
- Remove selected objects.
- Use keyboard shortcuts for common editing actions.
Application Interface
- Home, Dashboard, Help, About, and Login sections.
- Navigation and controls designed around the city-building workflow.
- Authentication-related interface and backend routes.
Backend
- Node.js runtime with Express.js.
- Modular route and configuration structure.
- Authentication-related request handling.
- MongoDB connectivity and file-based storage support, according to
  the configured application environment.
Technology Stack
  Area              Technologies
  Frontend          HTML5, CSS3, JavaScript
3D Rendering      Three.js
Model Loading     GLTFLoader
Camera Controls   OrbitControls
Object Editing    TransformControls
Backend           Node.js, Express.js
Database          MongoDB
Templating        EJS
Version Control   Git, GitHub
Keyboard Shortcuts
  Key          Action
  W          Translation mode
E          Rotation mode
R          Scaling mode
Esc        Deselect the selected object
Delete     Remove the selected object
Arrow keys   Navigation controls

Shortcut behavior may depend on the active workspace and current
selection.
Project Structure
The project is organized into frontend, 3D assets, and backend
components. The exact directory layout may vary between branches as
development continues.
UrbanForge/
├── assets/
│   └── models/              # 3D model assets
├── css/                     # Stylesheets
├── js/                      # Frontend JavaScript
├── views/                   # EJS views (backend-rendered pages)
├── src/
│   ├── config/              # Database and application configuration
│   ├── services/            # File storage and supporting services
│   ├── routes/              # Application routes
│   └── index.js             # Express application entry point
├── package.json
└── README.md
Some frontend files may also be located in the project root or in
separate page-specific folders.
Getting Started
Prerequisites
Install the following before running the application:
- Node.js and npm
- Git
- A MongoDB instance or MongoDB Atlas connection, if database-backed
  functionality is enabled
- A modern browser with WebGL support
1. Clone the repository
git clone <YOUR-REPOSITORY-URL>
cd UrbanForge
Replace <YOUR-REPOSITORY-URL> with the repository URL.
2. Install dependencies
From the directory containing the backend package.json, run:
npm install
3. Configure environment variables
Create a .env file in the backend directory and add the variables
required by the project's configuration.

For example:
PORT=3000
MONGODB_URI=<YOUR_MONGODB_CONNECTION_STRING>
SESSION_SECRET=<YOUR_SESSION_SECRET>
These are example variable names. Check the backend configuration files
and use the exact names expected by the current code. Do not commit real
database credentials, session secrets, or other sensitive values.
4. Start the backend
If the backend package defines the dev script, start it with:
npm run dev
Alternatively, if the configured entry point is src/index.js, run:
node src/index.js
5. Open the application
Open the frontend through the development setup used by your project. If
the application is served by Express, visit the local address printed by
the server in the terminal (for example, http://localhost:3000).

If the frontend is served separately, start it using the project's
configured frontend development server.
3D Asset Notes
- Keep model files in the asset directory expected by the application.
- The current project uses an assets/models location for 3D models.
- Ensure model paths referenced by the asset configuration match the
  actual file locations.
- GLTF/GLB models should be tested in the application after adding
  them.
- Use appropriately optimized models to help maintain smooth browser
  rendering.
Development Notes
- Keep frontend UI logic separate from Three.js scene and interaction
  logic where practical.
- Keep backend routes, configuration, and services modular.
- Test object selection and transformation after changes to raycasting
  or scene management.
- Check camera-control behavior when TransformControls are active.
- Validate model paths and browser console errors when assets fail to
  load.
- Avoid committing .env, database credentials, generated secrets, or
  private user data.
Current Scope
UrbanForge focuses on browser-based 3D city construction and
visualization. Its core workflow is based on the 3D workspace, model
integration, object selection, and object transformations.

Features such as advanced road-network generation, terrain editing,
multi-user collaboration, and urban analytics should be treated as
future enhancements unless they are implemented in the current version.
Future Enhancements
Potential areas for extending UrbanForge include:
- Saving and loading complete city layouts.
- Expanding the 3D asset library.
- Dedicated road and infrastructure construction tools.
- Terrain editing and elevation controls.
- Collaborative city editing.
- Advanced visualization and urban layout analysis.
Contributing
Contributions and suggestions are welcome.
1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Commit with a clear message.
5. Open a pull request describing the changes.
License
No license has been specified yet. Unless a license is added to this
repository, all rights remain with the project owner and reuse should
not be assumed to be permitted.
UrbanForge --- Design. Build. Visualize.
