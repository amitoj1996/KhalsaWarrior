# Khalsa Warrior - PC & Environment Setup Guide

## System Specifications
- **CPU:** AMD Ryzen 7 3700x
- **GPU:** NVIDIA RTX 3070
- **RAM:** 32GB
- **OS:** Windows 10/11

## 1. Unreal Engine 5 Setup
1.  **Download:** Install the Epic Games Launcher.
2.  **Engine Version:** Install the **Latest Stable Version** (e.g., UE 5.4 or newer).
3.  **Plugins:**
    - Ensure "Modeling Steps" is enabled.
    - Enable "Enhanced Input".

## 2. Visual Studio 2022 Setup
1.  **Installer:** Open Visual Studio Installer.
2.  **Version:** Use **Visual Studio 2022** (Latest Community Edition is fine).
3.  **Workloads:** Select **"Game development with C++"**.
4.  **Individual Components:** Ensure the following are checked:
    - **C++ Profiling Tools**
    - **Windows 10/11 SDK**
    - **IDE Support for Unreal Engine**

## 3. Version Control (Git + LFS)
*Since you are a solo developer, Git is much easier to manage than Perforce.*
1.  **Install Git:** Download and install Git for Windows.
2.  **Install Git LFS:** Run `git lfs install` in your terminal. This is crucial for handling large game assets.
3.  **Client:** Use **GitHub Desktop** or **SourceTree** for an easy interface.
4.  **Gitignore:** When creating the project, choose the default **Unreal Engine** gitignore template.

## 4. Project Folder Structure
Maintain this structure to keep the project clean:

- **KhalsaWarrior/** (Root)
    - **Content/**
        - **Maps/** (Levels)
        - **Blueprints/** (Game Logic)
            - **Characters/**
            - **Combat/**
        - **Materials/**
        - **Meshes/**
        - **UI/**
    - **Source/** (C++ Files)
        - **KhalsaWarrior/**
            - **Public/** (.h files)
            - **Private/** (.cpp files)
    - **Config/** (DefaultGame.ini, etc.)
    - **Docs/** (Move these guide files here later)

## 5. Naming Conventions
- **Blueprints:** `BP_Name`
- **Materials:** `M_Name`
- **Textures:** `T_Name`
- **Skeletal Meshes:** `SK_Name`
- **Static Meshes:** `SM_Name`
