## 1.5 Problem Statement

Photographs and videos record a real-world space as flat images. A single image cannot show the depth, dimensions, or layout of the space, and a collection of images does not let a viewer move through it. Computer vision research has produced methods that recover 3D structure from overlapping images, and some already exist as software. In practice, using them raises four problems that NeuralScene addresses.

**Problem 1: Reconstruction is hard for non-specialists to use.**
Turning images into a 3D model typically involves several technical stages, such as estimating camera positions, reconstructing geometry, and preparing the result for display. Each stage needs its own tools, parameters, and often a GPU. A user with ordinary photos and no computer-vision background has no simple end-to-end route to an interactive result. `[Evidence needed: Document 2 — survey of existing tools and their usability]`

**Problem 2: Failed captures are discovered too late.**
Reconstruction quality depends on how the scene was photographed, including image overlap, coverage, lighting, and motion blur. A user usually learns that a capture was inadequate only after long processing, when returning to the location may be costly or impossible. `[Evidence needed: Document 2]`

**Problem 3: A reconstructed scene is usually a visual object, not an understandable one.**
A reconstruction can be viewed, but a viewer cannot easily ask what is in it, how large something is, or how the space is laid out. Extracting this information is usually a separate manual task.

**Problem 4: Reconstruction is a long-running, resource-heavy process that is difficult to manage.**
Processing can take substantial time and compute. Without job tracking and stored results, users cannot see progress, retry failures, or return to earlier scenes.

**Problem statement (summary).**
Users who want an interactive, measurable, and understandable 3D version of a real environment lack an accessible, end-to-end system that guides capture, performs reconstruction, and makes the result explorable and queryable through a web browser.

**Who is affected.** The affected user groups are defined in Section 1.9 (Target Users and User Personas) and are not repeated here.

---

## 1.6 Project Objectives

### General Objective

To design, develop, and evaluate NeuralScene, a web-based platform that converts photographs and videos of real environments into interactive 3D scenes and provides tools to inspect, measure, and query them.

### Specific Objectives

Priorities follow Section 1.7. Measurable targets marked **TBD** are intentionally left open until Document 2 (Research & Feasibility Study) and Document 3 (Requirements Analysis) establish realistic values.

| ID | Objective | Priority (Proposed) | Success Measure |
|---|---|---|---|
| O1 | Accept user-uploaded photographs and videos and prepare them for reconstruction. | Must | Valid uploads are accepted. Invalid or unsupported files are rejected with a clear message. |
| O2 | Estimate camera poses and reconstruct a 3D representation from the prepared input. | Must | Reconstruction completes on a defined test dataset. Quality threshold **TBD**. |
| O3 | Display reconstructed scenes in an interactive browser viewer. | Must | A user can orbit, pan, and zoom a stored scene in a supported browser. Frame-rate target **TBD**. |
| O4 | Store scenes and track reconstruction jobs and their status. | Must | A user can see job status and reopen a completed scene. |
| O5 | Report reconstruction quality and coverage to the user. | Should | A report is produced for each completed scene. Metrics **TBD**. |
| O6 | Recognize objects or structural elements in scenes and answer natural-language questions about them. | Could | Evaluated on a defined test set. Accuracy target **TBD**. |
| O7 | Provide approximate 3D measurements and floor-plan generation. | Could | Measurement error tolerance **TBD**. |
| O8 | Offer capture guidance that helps users improve input quality. | Could | Guidance is given before or during capture. Evaluation method **TBD**. |
| O9 | Build the system through a documented, collaborative, version-controlled process. | Must | All members contribute through pull requests. Decisions are recorded in the repository. |
| O10 | Strengthen the team's practical competence in software engineering, computer vision, and 3D web technologies. | Must | Every member can explain the major design decisions. |

> **Assumption:** O10 assumes the project has a learning purpose. This is consistent with the beginner-level team but is not stated explicitly in the project brief.

---

## 1.7 Project Scope

> **Status: Proposed.** This is not an approved MVP. The MVP boundary must be confirmed by the team after Document 2 (Research & Feasibility Study) and a hardware check. Feature numbers refer to the twelve proposed core features of NeuralScene.

### 1.7.1 In Scope (Proposed MVP Candidate)

- Photograph and video upload (feature 1)
- Basic input preprocessing (feature 2)
- Camera pose estimation (feature 3)
- 3D reconstruction (feature 4)
- Interactive browser-based visualization (feature 5)
- Scene storage and retrieval (feature 6)
- Reconstruction job tracking and status (feature 7)
- Web application as the initial platform

### 1.7.2 Conditional (Included Only If Feasibility, Time, and Hardware Allow)

- Reconstruction quality and coverage analysis (feature 8)
- Object and structural element recognition (feature 9)
- Natural-language scene queries (feature 10)
- 3D measurements and approximate floor plans (feature 11)
- Intelligent capture guidance (feature 12)

### 1.7.3 Out of Scope for the First Release

The following advanced features are possibilities and not MVP commitments:

- Virtual object placement
- Scene editing and annotation
- Multiple-session scene merging
- Scene versioning and change detection
- 3D scene compression
- Export to formats such as GLB and PLY
- Mobile capture support
- AR/VR integration
- Collaborative scene interaction

### 1.7.4 Constraints

- The team has three members, all at beginner level.
- Reconstruction typically needs significant compute, often GPU-based. Available hardware is not yet known.
- The project follows a documentation-first workflow, and major decisions require team approval.
- The deadline and budget are not yet known.

### 1.7.5 Limitations

- Reconstruction quality depends on input quality. Poorly captured scenes may fail or produce inaccurate models.
- Measurements and floor plans will be approximate unless scale is established. The method for establishing scale is an open question.
- NeuralScene is not claimed to outperform any existing product.

---

## 1.8 Proposed Solution

NeuralScene proposes a web platform that guides a user from raw photos and videos to an explorable, analyzable 3D scene. The solution is organized around the following pipeline:

Photos/Videos → Input Preprocessing → Camera Pose Estimation → 3D Reconstruction → Scene Optimization → Scene Storage → Interactive 3D Viewer → AI-Powered Scene Intelligence

### 1.8.1 Pipeline Overview

| Stage | Purpose | Candidate Approaches (Not Selected) |
|---|---|---|
| Input preprocessing | Validate files and prepare frames | OpenCV |
| Camera pose estimation | Find where each image was taken | Structure-from-Motion, e.g. COLMAP (Schönberger & Frahm, 2016) |
| 3D reconstruction | Build a 3D representation of the scene | Multi-view stereo, NeRF (Mildenhall et al., 2020), 3D Gaussian Splatting (Kerbl et al., 2023) |
| Scene optimization | Clean and prepare the scene for display | To be researched |
| Scene storage | Keep scenes and job metadata | PostgreSQL, object storage |
| Interactive viewer | Explore the scene in a browser | Three.js, WebGL |
| Scene intelligence | Recognize objects, answer queries, and measure | PyTorch-based models, to be researched |

All entries in the third column are **candidates**. Technology selection is the subject of Document 2 and requires team approval. Nothing in this table is a decision.

### 1.8.2 How the Solution Addresses Each Problem

| Problem | Proposed Response |
|---|---|
| Problem 1: Hard for non-specialists | A single guided workflow in the browser that hides the intermediate technical stages. |
| Problem 2: Failed captures found too late | Quality and coverage analysis, plus capture guidance. |
| Problem 3: Scenes are visual but not understandable | Object recognition, natural-language queries, and measurement. |
| Problem 4: Long-running, resource-heavy processing | Asynchronous job processing with visible status and stored results. |

### 1.8.3 Solution Boundaries

This section describes *what* NeuralScene will do, not *how* it is built. The technology comparison belongs in Document 2 (Research & Feasibility Study) and the detailed architecture in Document 4 (System Design & Architecture).