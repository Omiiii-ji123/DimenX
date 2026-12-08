# Document 1: Project Introduction

> **Project / Repository Identity:** DimenX
>
> **Technical Platform Name:** NeuralScene
>
> **Document Status:** Working Draft — Sections 1.1–1.4 prepared by Member 1 for team review; Sections 1.5–1.8 drafted by Member 2; Sections 1.9–1.12 pending from Member 3. All capabilities described below are **proposed** concepts; application development, system architecture, and technology selection have not been finalized.

---

## 1.1 Project Title

**Project / Repository Identity:** DimenX

**Technical Product Name:** NeuralScene

**Full Technical Project Title:** **NeuralScene: AI-Powered 3D Reconstruction & Scene Intelligence Platform**

**Initial Platform Direction:** Web Application

---

## 1.2 Project Abstract

**NeuralScene** (*AI-Powered 3D Reconstruction & Scene Intelligence Platform*), developed under the **DimenX** project, is a proposed web-based software platform designed to transform ordinary photographs and videos of real-world environments into interactive digital 3D scene representations. Using standard consumer imagery as input, the proposed system aims to guide users through media intake, preprocessing, camera pose estimation, 3D reconstruction, scene optimization, and storage so that reconstructed environments can be explored directly through an interactive web viewer.

In addition to visual 3D rendering, NeuralScene proposes integrating artificial intelligence capabilities for scene intelligence—including automated scene understanding, natural-language querying of reconstructed environments, approximate spatial measurements, reconstruction quality and coverage analysis, and smart recapture guidance. Because ordinary monocular photographs lack absolute depth measurements, image-based reconstruction recovers relative 3D structure without intrinsic real-world scale; obtaining approximate metric measurements therefore remains a proposed capability that would depend on additional scale information (such as a known reference dimension, calibration, sensor data, or dedicated scale-estimation methods) and requires future evaluation. Furthermore, while interactive 3D scenes produced by the platform may serve as a visual foundation for digital-twin-oriented workflows, a reconstructed 3D model by itself is a digital 3D representation rather than a continuously synchronized digital twin; real-time sensor synchronization and live operational monitoring are not confirmed capabilities. At the current planning and documentation stage, all platform components, AI capabilities, and implementation approaches remain proposed concepts pending feasibility research, requirements definition, and team approval.

---

## 1.3 Introduction

Standard photographs and videos capture a physical space as two-dimensional (2D) projections. Although 2D imagery records visual appearance from fixed camera viewpoints, it cannot represent full spatial depth or allow a viewer to move freely through the space or inspect geometry from arbitrary angles. **3D reconstruction** addresses this by analyzing multiple overlapping 2D views of a scene to recover three-dimensional structure, relative camera positions, and visual appearance (Szeliski, 2022). The output of this process is a **digital 3D representation**—a virtual geometric or radiance-based model of the captured environment that can be stored, rendered, and inspected on screen.

It is important to distinguish a **digital 3D representation** from a **digital twin**. While a reconstructed 3D scene captures the visual and spatial state of an environment from recorded imagery, a digital twin typically refers to a virtual representation coupled with ongoing connections to its physical counterpart—such as periodic or real-time data synchronization, sensor feeds, or operational monitoring (Grieves & Vickers, 2017; International Organization for Standardization [ISO], 2021). NeuralScene focuses on generating **interactive digital 3D scene representations** from ordinary photos and videos; these representations may support inspection and digital-twin-inspired use cases, without implying continuous physical-to-virtual synchronization.

**Interactive 3D visualization** allows users to orbit, pan, zoom, and inspect a reconstructed scene inside a web browser. When paired with **AI-based scene understanding** and **natural-language interaction**, a reconstructed space becomes more than a static visual model: users could ask plain-language questions about what objects or structural elements are present, review reconstruction quality and coverage, request approximate measurements (subject to scale estimation), or receive smart recapture guidance when visual coverage is incomplete.

**NeuralScene** is proposed within the **DimenX** project as an integrated web application connecting these capabilities. At a high level, the proposed conceptual workflow comprises eight stages:

```mermaid
flowchart LR
    A["Photos / Videos"] --> B["Preprocessing"]
    B --> C["Camera Pose Estimation"]
    C --> D["3D Reconstruction"]
    D --> E["Optimization"]
    E --> F["Scene Storage"]
    F --> G["Interactive Web Viewer"]
    G --> H["Scene Intelligence"]
```

In this proposed workflow, uploaded photographs or videos undergo **preprocessing** (such as frame extraction from video and filtering of blurry inputs), followed by **camera pose estimation** to determine where each view was captured in space. **3D reconstruction** then builds an initial 3D scene model, **optimization** prepares it for efficient delivery, **scene storage** retains the resulting scene and associated metadata, an **interactive web viewer** renders the 3D scene in a browser, and **scene intelligence** provides AI-assisted analysis and querying. Detailed problem analysis, project objectives, scope boundaries, and candidate technical options are presented by Member 2 in Sections 1.5–1.8.

---

## 1.4 Background and Motivation

### Technological Background of Image-Based 3D Reconstruction

Recovering three-dimensional structure from overlapping 2D photographs is a well-established research area in computer vision. Classical photogrammetric and geometric pipelines commonly combine **Structure-from-Motion (SfM)**—which detects and matches visual features across images to estimate camera poses and a sparse 3D point cloud (Schönberger & Frahm, 2016)—with **Multi-View Stereo (MVS)** to compute denser depth and surface geometry from posed views (Schönberger et al., 2016).

Recent advances in neural and radiance-field rendering have expanded how 3D scenes can be represented from 2D imagery. **Neural Radiance Fields (NeRF)** demonstrated that a continuous volumetric scene representation can be optimized from posed photographs to synthesize novel viewpoints (Mildenhall et al., 2020). Subsequently, **3D Gaussian Splatting (3DGS)** introduced an explicit scene representation using anisotropic 3D Gaussians initialized from SfM point clouds and rendered through visibility-aware rasterization, achieving real-time novel-view rendering in published benchmarks while maintaining competitive visual quality (Kerbl et al., 2023). Together, SfM, MVS, NeRF, and 3DGS demonstrate that digital 3D representations can be constructed from ordinary cameras without specialized depth hardware.

At the same time, image-based reconstruction carries inherent geometric and practical constraints. First, because uncalibrated monocular photographs do not record absolute physical distance between camera positions, SfM recovers 3D structure only up to an unknown uniform scale factor (Szeliski, 2022; Schönberger & Frahm, 2016). Recovering approximate real-world dimensions therefore requires additional scale cues—such as a known reference dimension, a known metric camera baseline or other metric calibration constraint, auxiliary sensor data, or another scale-estimation method—meaning NeuralScene's proposed measurement capability requires careful feasibility evaluation rather than being assumed automatically accurate. Second, reconstruction fidelity depends directly on input-image quality and capture conditions, including sufficient viewpoint overlap, image sharpness, consistent lighting, visible surface texture for feature matching, adequate camera coverage across the scene, and scene stability without disruptive moving objects.

### Relevance of 3D Visualization, Digital Twins, and AI Scene Understanding

Demand for digital representations of physical spaces spans domains such as architectural documentation, interior planning, education, property inspection, and virtual collaboration. Digital twin literature highlights that virtual models provide greater practical utility when they support structured analysis and decision-making rather than passive viewing alone (Grieves & Vickers, 2017); for example, manufacturing standards such as **ISO 23247-1**—a manufacturing-specific digital twin framework—formalize how virtual representations connect to physical elements for monitoring and analytical workflows (ISO, 2021).

In parallel, multimodal vision-language models such as **CLIP** (Radford et al., 2021) have demonstrated open-vocabulary 2D visual recognition by aligning image and text embeddings. Building on this foundation, recent 3D scene-understanding studies such as **Language Embedded Radiance Fields (LERF)** (Kerr et al., 2023) and **LangSplat** (Qin et al., 2024) show how vision-language embeddings can be embedded into 3D radiance-field and Gaussian representations to support open-vocabulary 3D semantic querying and object localization. Exploring how such scene-understanding techniques can complement 3D reconstruction motivates a shift from passive 3D viewing toward searchable, analyzable digital 3D environments.

### Motivation for the Proposed Web Platform

In practice, working with image-based 3D reconstruction often involves multiple technical stages—such as frame preparation, camera pose estimation, model generation, and scene viewing—that can require specialized configuration or technical familiarity for non-specialist users (a challenge analyzed further in Section 1.5 and evaluated against existing tools in Document 2). NeuralScene is motivated by the practical goal of making 3D reconstruction and spatial analysis more approachable by unifying capture submission, interactive visualization, and scene intelligence in one guided web experience.

Delivering the interactive viewer through a **web application** is worth exploring because browser-based 3D graphics APIs—such as **WebGL** (Khronos Group, n.d.) and emerging **WebGPU** specifications (World Wide Web Consortium [W3C], n.d.)—can reduce the need for users to install dedicated desktop 3D applications. At the same time, actual rendering speed, visual quality, and feature availability in a browser depend heavily on the user's browser engine, device type, graphics hardware, and eventual implementation; WebGL and WebGPU support cannot be assumed to be uniform across all devices.

Similarly, because 3D reconstruction and AI inference can be computationally demanding, architectural options such as server-side processing, asynchronous job execution, and persistent scene storage represent **possible approaches** that warrant evaluation alongside client-side constraints. No system architecture or technology stack has been finalized; comparative technical evaluation and architectural selection are deferred to Document 2 (*Research & Feasibility Study*) and Document 4 (*System Design & Architecture*).

---

## Provisional References (Sections 1.1–1.4)

> **Consolidation Note:** These references support Sections 1.1–1.4 provisionally. Once Sections 1.1–1.12 from all three team members are integrated into `docs/01-project-introduction.md`, all references should be consolidated into one shared References section at the end of Document 1 (with no duplicate reference lists).

- Grieves, M., & Vickers, J. (2017). Digital Twin: Mitigating Unpredictable, Undesirable Emergent Behavior in Complex Systems. In *Transdisciplinary Perspectives on Complex Systems* (pp. 85–113). Springer. https://doi.org/10.1007/978-3-319-38756-7_4
- International Organization for Standardization (ISO). (2021). *ISO 23247-1:2021 — Automation systems and integration — Digital twin framework for manufacturing — Part 1: Overview and general principles*. https://www.iso.org/standard/75066.html
- Kerbl, B., Kopanas, G., Leimkühler, T., & Drettakis, G. (2023). 3D Gaussian Splatting for Real-Time Radiance Field Rendering. *ACM Transactions on Graphics* (SIGGRAPH 2023). https://arxiv.org/abs/2308.04079
- Kerr, J., Kim, C. M., Goldberg, K., Kanazawa, A., & Tancik, M. (2023). LERF: Language Embedded Radiance Fields. *Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV 2023)*. https://arxiv.org/abs/2303.09553
- Khronos Group. (n.d.). *WebGL Overview*. https://www.khronos.org/webgl/
- Mildenhall, B., Srinivasan, P. P., Tancik, M., Barron, J. T., Ramamoorthi, R., & Ng, R. (2020). NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis. *European Conference on Computer Vision (ECCV 2020)*. https://arxiv.org/abs/2003.08934
- Qin, M., Li, W., Zhou, J., Wang, H., & Pfister, H. (2024). LangSplat: 3D Language Gaussian Splatting. *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR 2024)*. https://arxiv.org/abs/2312.16084
- Radford, A., Kim, J. W., Hallacy, C., Ramesh, A., Goh, G., Agarwal, S., Sastry, G., Askell, A., Mishkin, P., Clark, J., Krueger, G., & Sutskever, I. (2021). Learning Transferable Visual Models From Natural Language Supervision. https://arxiv.org/abs/2103.00020
- Schönberger, J. L., & Frahm, J.-M. (2016). Structure-from-Motion Revisited. *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR 2016)*. https://openaccess.thecvf.com/content_cvpr_2016/html/Schonberger_Structure-From-Motion_Revisited_CVPR_2016_paper.html
- Schönberger, J. L., Zheng, E., Pollefeys, M., & Frahm, J.-M. (2016). Pixelwise View Selection for Unstructured Multi-View Stereo. *European Conference on Computer Vision (ECCV 2016)*. https://demuc.de/papers/schoenberger2016mvs.pdf
- Szeliski, R. (2022). *Computer Vision: Algorithms and Applications* (2nd ed.). Springer. https://szeliski.org/Book/
- World Wide Web Consortium (W3C). (n.d.). *WebGPU Specification*. https://www.w3.org/TR/webgpu/

---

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

### 1.9 Target Users and User Personas
NeuralScene target users fall into four primary groups:

Architecture, Engineering, and Construction (AEC) Students and Practitioners: Need fast visual site documentation, spatial layout checks, and approximate distance measurements without expensive LiDAR hardware or complex photogrammetry suites.
Interior Designers and Space Planners: Capture rooms using standard smartphones to visualize furniture layout, verify spatial flow, and share interactive browser walkthroughs with clients.
Property Inspectors, Real Estate Professionals, and Facility Managers: Document property condition, room coverage, and structural features remotely via browser-based 3D inspection and natural-language querying.
Educators, Researchers, and Everyday Creators: Convert physical labs, heritage artifacts, or study spaces into interactive, searchable 3D scenes for virtual demonstration and learning.

User Persona 1: Rohan (Civil / Architecture Student)
Profile: Final-year student, limited budget, owns mid-range laptop and smartphone, no deep computer vision or CUDA experience.
Goal: Capture studio models or site layouts with phone camera and inspect geometry in browser.
Pain Point: Desktop tools like COLMAP require manual parameter tuning, local GPU setup, and multi-step export pipelines.
NeuralScene Value: Single guided upload, automatic cloud/server reconstruction, browser viewer, and approximate scale measurement.

User Persona 2: Priya (Interior Designer / Property Consultant)
Profile: Independent consultant managing multiple residential sites, uses standard web browser on laptop/tablet.
Goal: Create shareable 3D room walkthroughs and quickly check room elements ("Where are electrical outlets?", "What is approximate wall width?").
Pain Point: Discovers blurry frames or missing corners only after leaving client site; static 2D photos fail to convey spatial depth.
NeuralScene Value: Coverage quality report, smart recapture guidance, and natural-language scene querying.

User Persona 3: Vikram (Campus Lab Coordinator / Educator)
Profile: Manages university lab equipment and virtual demonstrations for students.
Goal: Archive lab setups as interactive 3D scenes so remote students can orbit, zoom, and query equipment locations.
Pain Point: Building custom WebGL viewers from scratch requires specialized 3D graphics engineering.
NeuralScene Value: Persistent scene storage, job status tracking, and zero-install WebGL/WebGPU browser viewing.

### 1.10 Key Value Proposition and Differentiators
NeuralScene bridges the gap between complex computer vision reconstruction pipelines and passive 3D model viewers:

End-to-End Guided Workflow: Unifies upload, frame filtering, pose estimation, 3D reconstruction, optimization, and browser rendering into one cohesive web pipeline, removing manual CLI/desktop tool switching.
From Passive Geometry to Queryable Scene Intelligence: Combines 3D visual reconstruction with open-vocabulary semantic understanding, enabling users to ask plain-language questions, locate objects, and extract approximate measurements rather than merely orbiting static meshes.
Proactive Quality and Coverage Feedback: Evaluates reconstruction completeness and highlights blind spots or motion blur, helping non-specialist users fix capture gaps before losing site access.
Zero-Install Web Accessibility: Delivers interactive 3D exploration directly in standard web browsers via WebGL/WebGPU, avoiding heavy client software installations.
Transparent Asynchronous Execution: Provides persistent scene storage and real-time job tracking so long-running GPU reconstruction tasks remain manageable and reproducible.

### 1.11 Proposed System Workflow and User Journey
High-level user interaction follows six sequential steps across the proposed eight-stage technical pipeline:

Media Capture & Upload: User captures overlapping photos or video of target environment using standard camera and uploads files through NeuralScene web interface.
Validation & Preprocessing: System checks file formats, extracts video keyframes, filters blurry/corrupted frames, and notifies user if baseline input requirements fail.
Asynchronous Reconstruction Job: User monitors progress via job tracker while backend pipeline runs camera pose estimation, 3D scene reconstruction, and web-ready scene optimization.
Quality & Coverage Review: Upon completion, system generates coverage and quality diagnostics, offering recapture guidance if visual blind spots degrade model fidelity.
Interactive 3D Exploration: User opens stored scene in browser viewer to orbit, pan, zoom, and inspect spatial structure from arbitrary viewpoints.
AI Scene Intelligence & Measurement: User queries scene in natural language, inspects recognized objects/structural elements, and takes approximate 3D measurements (subject to scale calibration).


### 1.12 Document Summary and Transition to Next Phase
Document 1 establishes the conceptual foundation for NeuralScene (DimenX)—defining project identity, background in image-based 3D reconstruction and vision-language scene intelligence, four core user pain points, prioritized objectives (O1–O10), proposed MVP boundaries, target user personas, and end-to-end conceptual workflow.

All architectural components, AI models, reconstruction algorithms, and hardware targets remain provisional concepts pending empirical evaluation. Immediate next steps in the documentation lifecycle:

Consolidate Document 1: Merge Sections 1.1–1.12 into docs/01-project-introduction.md, unify references into a single alphabetical list, and conduct three-member cross-review.
Update Tracking Registers: Record Member 3 completion and cross-review status in DimenX_Team_Task_Tracker.docx, DimenX_Master_Documentation_Index.docx, and DimenX_Current_Project_State.docx.
Initiate Document 2 (02-research-and-feasibility.md): Benchmark existing reconstruction tools/APIs, evaluate hardware/GPU constraints, finalize scale-estimation feasibility, and lock approved MVP scope.

### Consolidated References
Grieves, M., & Vickers, J. (2017). Digital Twin: Mitigating Unpredictable, Undesirable Emergent Behavior in Complex Systems. In Transdisciplinary Perspectives on Complex Systems (pp. 85–113). Springer. https://doi.org/10.1007/978-3-319-38756-7_4
International Organization for Standardization (ISO). (2021). ISO 23247-1:2021 — Automation systems and integration — Digital twin framework for manufacturing — Part 1: Overview and general principles. https://www.iso.org/standard/75066.html
Kerbl, B., Kopanas, G., Leimkühler, T., & Drettakis, G. (2023). 3D Gaussian Splatting for Real-Time Radiance Field Rendering. ACM Transactions on Graphics (SIGGRAPH 2023). https://arxiv.org/abs/2308.04079
Kerr, J., Kim, C. M., Goldberg, K., Kanazawa, A., & Tancik, M. (2023). LERF: Language Embedded Radiance Fields. Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV 2023). https://arxiv.org/abs/2303.09553
Khronos Group. (n.d.). WebGL Overview. https://www.khronos.org/webgl/
Mildenhall, B., Srinivasan, P. P., Tancik, M., Barron, J. T., Ramamoorthi, R., & Ng, R. (2020). NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis. European Conference on Computer Vision (ECCV 2020). https://arxiv.org/abs/2003.08934
Qin, M., Li, W., Zhou, J., Wang, H., & Pfister, H. (2024). LangSplat: 3D Language Gaussian Splatting. Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR 2024). https://arxiv.org/abs/2312.16084
Radford, A., Kim, J. W., Hallacy, C., Ramesh, A., Goh, G., Agarwal, S., Sastry, G., Askell, A., Mishkin, P., Clark, J., Krueger, G., & Sutskever, I. (2021). Learning Transferable Visual Models From Natural Language Supervision. https://arxiv.org/abs/2103.00020
Schönberger, J. L., & Frahm, J.-M. (2016). Structure-from-Motion Revisited. Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR 2016). https://openaccess.thecvf.com/content_cvpr_2016/html/Schonberger_Structure-From-Motion_Revisited_CVPR_2016_paper.html
Schönberger, J. L., Zheng, E., Pollefeys, M., & Frahm, J.-M. (2016). Pixelwise View Selection for Unstructured Multi-View Stereo. European Conference on Computer Vision (ECCV 2016). https://demuc.de/papers/schoenberger2016mvs.pdf
Szeliski, R. (2022). Computer Vision: Algorithms and Applications (2nd ed.). Springer. https://szeliski.org/Book/
World Wide Web Consortium (W3C). (n.d.). WebGPU Specification. https://www.w3.org/TR/webgpu/

### Appendix: Required Team Tracking Updates
Master Documentation Index (01-project-introduction.md): Update status from Not Started to Draft Completed (Sections 1.1–1.12 merged; pending team cross-review).
Team Task Tracker: Record Member 3 completion for Sections 1.9–1.12 and assign Member 1 & Member 2 as cross-reviewers.
Current Project State: Update Section 7 (Documentation Progress) for Document 1 to Draft Completed and move Document 2 (02-research-and-feasibility.md) into Section 8.2 (Currently In Progress).

