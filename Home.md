# SunshineEngine

<img width="256" height="256" alt="SunshineLogo_transparent" src="https://github.com/user-attachments/assets/a9f69070-cf78-493e-8116-5f4a07157a4f" />

## 1. Overview Guide

📺 Watch the overview video here:
- [YouTube](https://youtube.com/playlist?list=PLYaUtvngCOWkHuXNp-mbLQ_tkmgm7sHEm&si=J-wMjmR6qrSwSEhl)
- [VK Video](https://vkvideo.ru/playlist/359543554_2)

> More videos will be released as the engine continues to be updated.

***

## 2. SunshineEngine Repository

🔗 [https://github.com/ravilkooo/SunshineEngine](https://github.com/ravilkooo/SunshineEngine)

***

## 3. Requirements

- **CMake** version **3.20+**  
- **Visual Studio 2022** or **JetBrains Rider**

***

## 4. Downloading and Installing SunshineEngine

### 1) Clone the repository
```bash
git clone https://github.com/ravilkooo/SunshineEngine.git
```

### 2) Configure projects via CMake

**Option 1:**  
Run the `configure_solution.bat` file in the repository root.

**Option 2:**  
Open `cmd` / `PowerShell` in the repository folder and execute:
```bash
mkdir build
cd build
cmake .. -G "Visual Studio 17 2022" -A x64
```

### 3) Open the solution
Open the `Sunshine.sln` file in **Visual Studio 2022** or **Rider**.

### 4) Build the solution
In Visual Studio, open **CMakePredefinedTargets** and build the **ALL_BUILD** target.

### 5) Copy `fmodL.dll`
Copy the file from:
```
$RepoFolder$\ThirdParty\FMOD\api\lib\x64\fmodL.dll
```
to:
```
$RepoFolder$\build\bin\Debug
```

### 6) Copy `fmod.dll`
Copy the file from:
```
$RepoFolder$\ThirdParty\FMOD\api\lib\x64\fmod.dll
```
to:
```
$RepoFolder$\build\bin\Release
```

### 7) Set the startup project
In the Solution Explorer, right-click **SunshineEditor** → **Set as Startup Project**.

### 8) Launch the editor
Run the **SunshineEditor** configuration (*Debug x64* or *Release x64*) — the engine editor will open.

***

