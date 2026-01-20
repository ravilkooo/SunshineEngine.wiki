# 📂 SunshineEngine — Directory Structure

This page describes the key folders and files inside the **SunshineEngine** directory, as well as the required structure for individual game projects.

***

## 🏗️ Root Directory Overview

Below is an overview of the main folders and important files in the **root directory** of the engine:


| Path | Description |
| :-- | :-- |
| **`build/`** | Folder where the engine and third-party libraries are built. |
| **`Projects/`** | Contains all active and test projects used with the engine. |
| **`Projects/DefaultScene/`** | Example project demonstrating a basic scene setup. |
| **`configure_solution.bat`** | Batch file that automatically configures and generates the solution for the engine and editor. |
| **`SunshineEngine/`** | Contains the **core engine source code**. |
| **`SunshineEditor/`** | Contains the **editor application source code**. |
| **`ThirdParty/`** | Stores all **third-party libraries** used by the project. |


***

## 🧩 Project Directory Structure

Each project inside the `Projects/` folder should follow this standard structure:

```
$project_dir$/
|— Meshes/       — contains 3D object meshes in .obj format
|— Scripts/      — contains Lua scripts (.lua) used by PlayerController and LuaComponent
|— Textures/     — contains texture files in .dds format
|— scene.json    — the main scene save file (automatically created when a project is generated)
```

> [!WARNING]
> Maintaining this structure is essential for the engine to correctly load and link assets at runtime.

***