# Specular Reflection Simulator

A real-time ray tracing rendering library built in **Vulkan (C++)** designed to simulate multi-bounce specular reflections and occlusions for automated vehicle paint inspection.

## Overview

Detecting paint defects and surface irregularities on vehicle bodies traditionally relies on manual inspection by human reviewers—a process that is time-consuming, subjective, and prone to fatigue.

This project addresses that challenge by simulating how light interacts with reflective automotive surfaces. By accurately rendering specular reflections and environmental occlusions in real time, the simulator enables the analysis of surface anomalies and helps validate inspection setups virtually.

## Key Features

* **Real-Time Vulkan Ray Tracing:** Leverages the Vulkan ray tracing pipeline for high-performance, hardware-accelerated reflection rendering.
* **Secondary Reflections & Bounces:** Simulates multi-bounce specular rays across complex, curved vehicle geometries to capture subtle surface distortions.
* **Occlusion Handling:** Accurately computes ray visibility and self-occlusions to ensure physically consistent reflection behavior.
* **Extensible Testbed:** Supports loading and evaluating multiple 3D vehicle models under configurable inspection scenarios.

## Architecture

The codebase is organized into two main layers:

* **Core Vulkan Library (VulkanRenderer):** Encapsulates the underlying Vulkan infrastructure, acceleration structures, ray tracing pipelines, and shader management.
* **Application Layer:** Implements the high-level environment used to load vehicle meshes, configure scene parameters, and run reflection simulations.

## Demo & Thesis

* **Demo Video:** [Watch the system showcase](#) *(https://github.com/otapogit/Vulkan_Rays_Cpp/raw/master/demovideo.mp4)*
* **Master's Thesis:** [Read the full thesis document (Spanish)](#) *(https://github.com/otapogit/TFG_Procedural/blob/main/Thesis_carlos_turro.pdf)*
