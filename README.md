# High-Fidelity Mesh Reconstruction and Texturing from 3D Gaussian Splatting for Production Pipelines

> **Note:** This repository is currently anonymized for the double-blind peer review process of WSCG. 

## Overview
This repository contains the official implementation for extracting high-fidelity, vertex-colored 3D meshes directly from trained 3D Gaussian Splatting (3DGS) scenes. 

Our pipeline is designed to bridge the representation gap between 3DGS and traditional polygonal workflows used in animation, simulation, and artistic editing.

## Pipeline Features
* **Hardware-Accelerated Depth Generation:** Fast, strict first-hit depth rasterization using OpenGL.
* **Surface Reconstruction:** Multi-view consistent TSDF integration combined with Marching Cubes.
* **Multi-View Vertex Coloring:** Median-aggregated color projection directly from 3DGS renders.

## Code & Data Availability
The full C++ source code, extraction scripts, and sample data from our high-resolution studio datasets will be uploaded here upon the acceptance and publication of the paper. 

## Prerequisites (Upcoming)
* C++ 17 or higher
* OpenGL
* CMake
* A trained 3DGS model (Compatible with ImprovedGS+)

*Detailed installation and usage instructions will be provided when the source code is published.*
