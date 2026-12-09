## 2.6 Research Gap

> **Status: Proposed.** The gaps below are hypotheses based on the sources reviewed on 9 December 2026. They are not the result of a systematic literature review. The absence of a feature in the sources reviewed is not proof that it does not exist.

### 2.6.1 What Already Exists

| Category | Examples | What they cover | Evidence level |
|---|---|---|---|
| Commercial capture platforms | Polycam, KIRI Engine, Luma AI | Photogrammetry, Gaussian splat capture, 3D viewing and sharing. Polycam also markets floor plans, collaboration comments and automated property reports with measurements. KIRI Engine markets photo scan, LiDAR scan, Gaussian splatting, and a room-scan floor plan feature. | [Sourced] vendor pages and press coverage (Polycam, 2025; AEC Magazine, n.d.; KIRI Innovation, n.d.). Luma's features rest only on a competitor's description, so they are [Unverified]. |
| Open reconstruction software | COLMAP, Nerfstudio, the Gaussian splatting reference code, gsplat | Camera pose estimation and training of 3D representations. Used by researchers and technical users through code and command-line tools. | [Sourced] (COLMAP, n.d.; Kerbl et al., 2023; Ye et al., 2025) |
| Feed-forward 3D models | VGGT, Depth Anything 3 | Predict camera parameters, depth and point maps directly from images, without classical iterative optimization. | [Sourced] (Wang et al., 2025; Lin et al., 2025) |
| Language-queryable 3D scenes | LERF, LangSplat, Language Embedded 3D Gaussians | Open-vocabulary text queries over reconstructed scenes. Research prototypes, evaluated mainly on research benchmarks. | [Sourced] (Qin et al., 2024; Shi et al., 2023) |
| Capture guidance | IntelliCap and mobile object-centred capture guidance, plus active view-planning work | Guide users or robots toward better views to improve reconstruction quality. | [Sourced] (Yasunaga et al., 2025; arXiv:2604.19216) |

### 2.6.2 Identified Gaps (Hypotheses)

| ID | Proposed gap | Basis | Evidence level |
|---|---|---|---|
| G1 | **Integration gap.** Capture guidance, reconstruction, quality reporting and language querying appear in the sources as separate research prototypes or separate products. In the sources reviewed, no single open, documented, browser-based workflow combines them. | Sources in 2.6.1 treat these capabilities separately. | [Inference]. Needs a systematic review in Document 2 (2.1–2.5). |
| G2 | **Capture-guidance gap.** The guidance work reviewed targets object-centred capture, AR prototypes, or robot view planning. Room-scale guidance for ordinary users through a web workflow was not found in the sources reviewed. | Yasunaga et al. (2025); arXiv:2604.19216; active-reconstruction papers | [Inference] |
| G3 | **Language-query practicality gap.** Language-embedded 3D methods store high-dimensional features per Gaussian, which the authors themselves describe as memory-intensive. Their evaluation setting is research benchmarks, not beginner-deployable web applications. | Qin et al. (2024); Szilagyi et al. (2025) | [Sourced] for the memory claim. [Inference] for the practicality conclusion. |
| G4 | **Transparency and reproducibility gap.** Commercial tools do not expose their reconstruction settings or quality criteria. Some open research code has non-commercial terms, which complicates building a reproducible product on it. | Inria–MPII licence text for the reference Gaussian splatting code | [Sourced] for the licence. [Inference] for the transparency claim. |
| G5 | **Trustworthy-measurement gap.** Measurements from photos alone have scale ambiguity unless a scale reference is supplied or estimated. How reliable such measurements are for casual captures has to be tested, not assumed. | Metric depth models exist (Lin et al., 2025), but their accuracy on NeuralScene's inputs is unknown. | [Inference]. Requires experimental validation. |

### 2.6.3 What NeuralScene Does Not Claim as a Gap

- Floor-plan generation and measurement are **already offered commercially** (Polycam, 2025; AEC Magazine, n.d.). NeuralScene does not claim these are new.
- NeuralScene does not claim new reconstruction algorithms. Its contribution, if validated, is integration, usability and transparency.
- No claim is made that NeuralScene will outperform any existing product.

### 2.6.4 Validation Required Before Approval

1. Run a structured search (Google Scholar, arXiv, product documentation) for existing integrated systems.
2. Test at least two commercial tools on the same capture to record what they actually output.
3. Record the date of every product claim, because commercial feature sets change quickly.

---

## 2.7 Proposed Innovation and Differentiation

> **Status: Proposed.** Differentiation items are hypotheses to be tested, not guaranteed advantages. This section must stay consistent with Section 1.11 (Unique Value Proposition).

### 2.7.1 Nature of the Innovation

[Inference] A three-member beginner team can realistically contribute through **integration, usability and transparency**. Inventing new reconstruction algorithms is not realistic for this team, so NeuralScene's innovation is framed as combining existing techniques into one workflow and evaluating it honestly.

### 2.7.2 Innovation Candidates

| ID | Candidate | Gap addressed | Type | Main risk | Status |
|---|---|---|---|---|---|
| I1 | A single browser workflow from upload to explorable scene with job status and a quality and coverage report. | G1 | Integration | Pipeline failures on poor inputs. | Proposed |
| I2 | Capture-quality checks (for example blur and overlap screening) before reconstruction, with feedback to the user. Real-time on-device guidance is a later stage. | G2 | Application of known techniques | Heuristics may not predict reconstruction success. | Proposed |
| I3 | Natural-language scene queries built from 2D open-vocabulary segmentation of the source images, with the results mapped into the 3D scene. This is a design idea intended to avoid training a per-scene language field. | G3 | Application and design | Unvalidated. The lifting step may be inaccurate or slow. | Hypothesis |
| I4 | Measurements reported with a stated uncertainty and a user-supplied scale reference option. | G5 | Application | Error may be too large for some uses. | Proposed |
| I5 | A documented component and licence audit, so the team knows what can legally be used and redistributed. | G4 | Process | Audit may rule out preferred components. | Proposed |

### 2.7.3 Differentiation Hypotheses

| Dimension | Typical existing offering | NeuralScene hypothesis | How it will be tested |
|---|---|---|---|
| Workflow | Separate tools or closed apps | One open, documented browser pipeline | Walkthrough with test users who have no 3D experience |
| Capture feedback | Mostly after processing | Feedback on input quality before long processing | Compare failure rates with and without the checks |
| Scene understanding | Viewing and measuring | Text queries over recognized objects | Query accuracy on a team-labelled test scene |
| Transparency | Closed processing | Visible settings, quality metrics and licences | Documentation review |

### 2.7.4 Limits on Claims

- Differentiation is stated as a hypothesis until a measurement or user test supports it.
- Priority follows the scope tiers in Section 1.7: I1 is MVP-level. I2 to I4 are conditional.

---

## 2.8 3D Reconstruction Techniques: Comparative Study

> **Status: Proposed.** The recommendation in 2.8.5 is an AI suggestion and not an approved decision.

### 2.8.1 Concepts for Beginners

- **Structure-from-Motion (SfM):** finds where each photo was taken and builds a sparse 3D point set by matching features across images (Schönberger & Frahm, 2016).
- **Multi-View Stereo (MVS):** uses those camera positions to estimate a dense 3D surface or point cloud.
- **Neural Radiance Fields (NeRF):** trains a neural network to represent the scene and render new viewpoints (Mildenhall et al., 2020).
- **3D Gaussian Splatting (3DGS):** represents the scene as many small 3D Gaussians that are rendered quickly (Kerbl et al., 2023).
- **Feed-forward models:** a pretrained network predicts camera parameters, depth and point maps directly in one pass (Wang et al., 2025; Lin et al., 2025).

### 2.8.2 Evaluation Criteria

Technical suitability, visual quality, geometric accuracy for measurement, compute and GPU needs, implementation complexity for beginners, documentation quality, licensing, cost, scalability, and web-viewing compatibility. Criterion weights are **to be set by the team**.

### 2.8.3 Comparison

| Technique | Output | GPU needs | Licence | Fit for NeuralScene features | Evidence |
|---|---|---|---|---|---|
| **COLMAP SfM + MVS** | Camera poses, sparse points, dense point cloud or mesh | SfM has CPU modes. Dense MVS depends on CUDA. | BSD (COLMAP, n.d.) | Explicit geometry suits measurement and floor plans. The web viewer needs mesh or point-cloud support. | [Sourced] |
| **NeRF family** | Implicit neural scene | Trained on GPU. Variants differ. | Varies by implementation: **check each one** | Geometry is not explicit, so measurement is harder. Web rendering is less mature. | [Sourced] for the method. [Inference] for the fit. |
| **3DGS, reference code** | Gaussian scene (PLY) | CUDA GPU with compute capability 7.0+. 24 GB VRAM is recommended to reach paper-quality results. | Inria and MPII licence: research and non-commercial use only | Strong visual quality and real-time rendering. Geometry is less direct for measurement. | [Sourced] (graphdeco-inria, n.d.; Inria and MPII, n.d.) |
| **3DGS, gsplat library** | Gaussian scene | CUDA. Reported to use up to 4× less memory and up to 10% less training time than the original code. | Apache 2.0 | Same output type as above with a more permissive licence. | [Sourced] (Ye et al., 2025) |
| **Feed-forward (VGGT, DA3)** | Poses, depth, point maps | GPU. VGGT's authors report reconstruction in under one second for scenes of modest size. | VGGT: original checkpoint non-commercial, with a separate gated commercial checkpoint. DA3: Base and Small Apache 2.0, Large and Giant CC BY-NC 4.0. | Fast. VGGT can export COLMAP format, so it can feed 3DGS training. Accuracy limits on large indoor scenes are not established here. | [Sourced] for licences and export. [Unverified] for accuracy on NeuralScene data. |

### 2.8.4 Candidate Pipeline Combinations

| Option | Pose estimation | Reconstruction | Strength | Weakness |
|---|---|---|---|---|
| A | COLMAP | COLMAP dense (MVS) | Explicit geometry, mature | Dense step needs CUDA. Visual quality is lower than splats. |
| B | COLMAP | 3DGS through gsplat | Visual quality, web-friendly rendering | Needs a CUDA GPU. Geometry is less direct. |
| C | VGGT or DA3 | 3DGS through gsplat | Faster pose step | Licence terms vary by checkpoint. Accuracy unverified. |
| D | COLMAP | Splat for viewing plus dense point cloud for measurement | Covers visual and measurement needs | Two outputs to build and store. |

### 2.8.5 Preliminary Recommendation (Not Approved)

**Decision required:** choose the reconstruction approach for the MVP.

| Item | Content |
|---|---|
| Alternatives | Options A to D above. |
| Suggested direction | Evaluate **Option B** (COLMAP + gsplat) as the visual baseline and **Option A** as the measurement baseline, then decide on Option D based on results. Treat the reference 3DGS code as research-only. Treat feed-forward models as an experimental accelerator. |
| Implications | The team needs CUDA GPU access for B and the dense step of A. |
| Costs and risks | GPU access cost is unknown (see 2.10). Pipeline quality on casual captures is untested. |
| Needs team approval | Final method, evaluation dataset, and the hardware plan. |

**Proposed benchmark:** the team's own captures plus one public benchmark scene, measuring PSNR, SSIM and LPIPS on held-out views, runtime, peak VRAM and failure rate. These metrics are used in the gsplat evaluation tooling (nerfstudio-project, n.d.). Acceptance thresholds are **TBD**.

---

## 2.9 AI/ML Techniques and Model Research

> **Status: Proposed.** All models listed are candidates. Licences must be reviewed before any model is adopted.

### 2.9.1 AI Tasks Mapped to Features

| Feature (Section 1.7) | AI or CV task |
|---|---|
| 8. Quality and coverage analysis | Image quality metrics, SfM statistics, view coverage |
| 9. Object and structural recognition | Open-vocabulary 2D segmentation, lifted to 3D |
| 10. Natural-language queries | Language-to-query translation, object lookup |
| 11. Measurement and floor plan | Scale estimation, geometry analysis |
| 12. Capture guidance | Coverage analysis, view recommendation |

### 2.9.2 Candidate Techniques

| Task | Candidate | Key facts | Licence and hardware notes | Beginner complexity |
|---|---|---|---|---|
| Open-vocabulary segmentation | **SAM 3** (Carion et al., 2025) | Finds and segments all instances of a concept described by a short text phrase or an image example. 848M parameters. | Released under Meta's custom **SAM License**, not a standard open-source licence. Review terms before use. GPU recommended. | Medium |
| 3D language fields | **LERF**, **LangSplat** (Qin et al., 2024), **Language Embedded 3D Gaussians** (Shi et al., 2023) | LangSplat reports being 199× faster than LERF at 1440×1080. Per-Gaussian language embeddings are memory-intensive. | Check each repository's licence. Needs a trained 3DGS or NeRF scene first. | High |
| Lightweight scene queries | 2D segmentation on source images, with masks projected into 3D using camera poses and depth | **Design idea. Not validated.** Avoids training a language field. | Depends on the chosen segmenter. | Medium to high |
| Metric depth and scale | **Depth Anything 3 Metric-Large** (Lin et al., 2025) | Metric depth in metres is computed as the model output × focal length in pixels ÷ 300. | Apache 2.0 for this checkpoint. Other DA3 checkpoints differ (see 2.8.3). | Medium |
| Scale reference | User-supplied known distance or object | Simple and transparent. | No model needed. | Low |
| Quality analysis | Blur detection, feature-match counts, SfM registration ratio, reprojection error, held-out view metrics | Classical measures. [Assumption] The exact set of outputs available from COLMAP must be confirmed in its documentation. | CPU-friendly. | Low to medium |
| Capture guidance | Rule-based feedback first. Research prototypes use coverage analysis (arXiv:2604.19216) and AR with semantic guidance (Yasunaga et al., 2025). | Real-time on-device guidance is substantially harder than post-capture feedback. | Mobile development would be required. | Medium to high |
| Natural-language interface | An LLM translating a user question into a structured object query | **Design pattern only.** No model or vendor is selected. | Cost, latency and data privacy must be evaluated. | Medium |
| Floor-plan generation | Analysis of reconstructed geometry (for example wall detection from a point cloud) | No specific method selected. Commercial implementations exist. | Research required. | High |

### 2.9.3 Constraints and Considerations

- **Licensing varies per model checkpoint** and can differ between the code and the weights (see VGGT and DA3).
- **Privacy:** uploaded photos of interiors may contain people or personal information. Data retention and user consent need a policy in Document 3.
- **Fast-moving field:** newer model versions appear frequently (for example SAM 3.1 is referenced by Meta's SAM 3 page). Pin exact versions and record them in the Architecture Decision Records.

### 2.9.4 Evaluation Plan for AI Components (Targets TBD)

| Component | Proposed metric | Ground truth |
|---|---|---|
| Object recognition | Per-class precision and recall, mask IoU | Team-labelled test frames |
| Language queries | Share of queries returning the correct object | Team-written question set |
| Measurement | Absolute and relative error | Tape-measured distances |
| Quality analysis | Agreement between predicted and actual reconstruction success | Reconstruction outcomes on test captures |

### 2.9.5 Preliminary Recommendation (Not Approved)

[Inference] Start with classical quality analysis and a user-supplied scale reference, since both are low-risk. Prototype segmentation with a pretrained model used only for inference. Defer trained 3D language fields and automated floor plans until the core pipeline works. The team approves which AI features enter the MVP.

---

## 2.10 Technical Feasibility

> **Status: Proposed.** Ratings below are preliminary judgements made **before any prototyping**. They must be replaced by results from the technical spikes in 2.10.8.

### 2.10.1 Feasibility Dimensions

Technical, hardware and compute, skills and complexity, licensing, cost, schedule, and risk.

### 2.10.2 Feature-Level Assessment

| Feature | Rating | Reasoning | Evidence |
|---|---|---|---|
| 1. Upload | High | Standard web engineering. | [Inference] |
| 2. Preprocessing | High | Frame extraction and blur screening use common OpenCV functions. | [Inference] |
| 3. Camera pose estimation | High with COLMAP | Mature, BSD-licensed, with CPU modes and CUDA acceleration. | [Sourced] |
| 4. Reconstruction | Medium | Depends on GPU access and memory limits. | [Sourced] for requirements |
| 5. Browser viewer | Medium to high | Spark is an MIT-licensed three.js splat renderer targeting WebGL2. | [Sourced] (World Labs, n.d.) |
| 6. Storage and retrieval | High | Standard database and file storage. | [Inference] |
| 7. Job tracking | Medium | Asynchronous queues add complexity for beginners. | [Inference] |
| 8. Quality analysis | Medium | Simple measures are easy. Predicting success is harder. | [Inference] |
| 9. Object recognition | Medium | Pretrained segmentation used for inference. Licence review needed. | [Inference] |
| 10. Language queries | Low to medium | Depends on the chosen approach (see 2.9.2). | [Inference] |
| 11. Measurement | Medium | Needs a reliable scale source. | [Inference] |
| 11. Floor plan | Low | Research-level task for a beginner team. | [Inference] |
| 12. Capture guidance | Low to medium | Post-capture feedback is easier than real-time guidance. | [Inference] |

### 2.10.3 Hardware and Compute

| Component | Documented requirement |
|---|---|
| COLMAP | CPU-based SfM is possible. Dense MVS and GPU acceleration depend on CUDA (COLMAP, n.d.). |
| 3DGS reference code | CUDA GPU, compute capability 7.0+. 24 GB VRAM recommended for paper-quality results. Its FAQ describes smaller-VRAM configurations. |
| gsplat | CUDA. Reported up to 4× less training memory than the reference code (Ye et al., 2025). |
| VGGT | GPU. Authors' runtime benchmarks were run on an H100, so runtime on team hardware is **unknown**. |
| Web viewer | Spark targets WebGL2, so the viewer does not require a powerful GPU on the user's device. |

| Scenario | Probable consequence | Evidence |
|---|---|---|
| **A. No NVIDIA GPU available** | The reconstruction stage is blocked or must run on external compute. CPU-only SfM may still work for pose estimation. | [Inference] |
| **B. Consumer NVIDIA GPU** | 3DGS likely requires reduced image resolution or memory-saving settings. Quality limits must be measured. | [Inference] |
| **C. Rented cloud GPU** | Removes the hardware blocker and adds recurring cost. | [Inference] |

**Cost estimate: TBD.** No prices are quoted here. They must be taken from the providers' official pricing pages after the team decides on a scenario.

### 2.10.4 Software Compatibility

- The 3DGS reference code documents a CUDA SDK 11 setup and notes that CUDA 12 environments may work if the PyTorch and CUDA versions match.
- COLMAP CUDA builds require a manual build or a prebuilt CUDA package on Linux and Windows.
- [Likely] Matching Python, PyTorch, CUDA and compiler versions is a common source of beginner setup failures, so a pinned, documented environment is a Phase 5 priority.

### 2.10.5 Skills and Complexity

| Area | Beginner difficulty | Note |
|---|---|---|
| Web frontend and 3D viewer | Medium | Three.js concepts and splat loading are new for beginners. |
| Backend API and database | Low to medium | Well documented. |
| Reconstruction pipeline | High | GPU setup and parameter tuning. |
| AI model integration | Medium to high | Model licences, memory, and evaluation. |

### 2.10.6 Licensing Feasibility

| Component | Licence | Implication |
|---|---|---|
| COLMAP | BSD | Permissive. Its third-party dependencies are licensed separately and may affect the final licence. |
| gsplat | Apache 2.0 | Permissive. |
| 3DGS reference code | Inria and MPII, non-commercial | Research and evaluation use only. Avoid in anything that could be commercialized without permission. |
| VGGT | Original checkpoint non-commercial. A separate commercial-use checkpoint exists, excluding military use, and is gated. | Pick the checkpoint deliberately. |
| Depth Anything 3 | Mixed by checkpoint (Apache 2.0, CC BY-NC 4.0) | Verify the licence of the exact checkpoint. |
| SAM 3 | Meta SAM License | Custom terms. Read before use. |
| Spark | MIT | Permissive. |

[Assumption] The project's intended use (academic, portfolio or commercial) has not been confirmed. This is not legal advice, and the team should confirm licence terms from the primary licence files before adoption.

### 2.10.7 Risk Register

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R1 | No suitable GPU access | Unknown | High | Decide the hardware scenario in Phase 2. Prototype on a small dataset. |
| R2 | Reconstruction fails or is poor on casual captures | Medium | High | Quality checks. Documented capture guide. Realistic test data. |
| R3 | Licence blocks a preferred component | Medium | Medium | Complete the licence audit before choosing. |
| R4 | Environment and version incompatibilities | High | Medium | Pinned environments and written setup instructions. |
| R5 | Measurement error too large | Medium | Medium | Scale reference option. State uncertainty. |
| R6 | Scope grows beyond team capacity | High | High | Hold the MVP to Section 1.7 tiers. Treat AI features as conditional. |
| R7 | Privacy issues with uploaded interiors | Medium | Medium | Retention policy and consent notice. |
| R8 | Libraries and models change quickly | High | Low to medium | Pin versions and record them in ADRs. |

### 2.10.8 Technical Spikes (Time-Boxed Tests)

| Spike | Purpose | Success criterion |
|---|---|---|
| S1 | Run COLMAP on a small sample dataset | Poses estimated, results viewable. Criterion to be set. |
| S2 | Train a splat scene with gsplat from S1 output | Training completes on available hardware. Peak VRAM recorded. |
| S3 | Load the S2 result in a Spark-based viewer | Scene renders in a supported browser. |
| S4 | Run SAM 3 on sample frames | Text-prompted masks produced. Licence reviewed. |
| S5 | Measure known distances in a test scene | Error recorded against tape measurements. |

### 2.10.9 Feasibility Conclusion (Preliminary)

[Inference] The core MVP chain (features 1 to 7) looks **conditionally feasible** if the team obtains CUDA GPU access, because every stage has documented open tooling. The AI features (8 to 12) range from feasible (basic quality analysis) to high-risk (automated floor plans). Before this conclusion can be approved, the team needs to resolve the hardware scenario, deadline, intended use for licensing, and the outcomes of spikes S1 to S5.