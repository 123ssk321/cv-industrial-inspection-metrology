# Industrial Inspection and Metrology execution plan

## Outcome and evidence

Build a replayable inspection-design package for planar mounting plates: detect missing holes, extra slots, and outline notches; measure one nominal 50-mm hole-center distance with ±0.5-mm tolerance. A reviewer receives anomaly evidence, dimensional uncertainty, and pass/fail/review decisions. This is a simulator and configuration product until real measurement capability is independently established. The public repository exists; implementation remains inactive until explicit activation. Follow the parent-supplied `AGENTS.md`.

Grounding is *Research report 2: high-effort computer-vision projects for a solo builder*, 2026-10-16, section 4. Existing primary citations are [OpenCV calibration](https://docs.opencv.org/5.0/main_modules/calib.html), [MVTec AD 2](https://www.mvtec.com/research-teaching/datasets/mvtec-ad-2), and [Isaac Sim generation](https://docs.isaacsim.omniverse.nvidia.com/5.0.0/synthetic_data_generation/index.html). The report identifies MVTec AD 2 as non-commercial. Exclude it from this product's training and evaluation unless explicit compatible permission is obtained. No new research is performed.

## Data and default architecture

Generate self-authored plate geometry, calibration boards, camera poses, materials, lighting, blur, sensor noise, exact defect masks, and physical dimensions. Default to Blender offline rendering and analytic geometry; Isaac Sim is unnecessary. Separate defect mechanisms from nuisance variation. Store ground truth separately from runtime inputs. No manual collection, labeling, or example curation is permitted. Optional public annotated data requires verified image, annotation, derivative, and commercial-use rights.

Use Python 3.12, NumPy, OpenCV, Pydantic, SQLite, FastAPI, and a small HTML review interface. Pin compatible versions during activation. `src/im/{generate,calibrate,rectify,measure,anomaly,decide,report,api}.py` separates geometry, anomaly scoring, and decision logic.

`InspectionInputV1` contains image hash, fixture ID, nominal-spec ID, calibration ID, provenance, and acquisition configuration. `CalibrationV1` contains intrinsics, distortion, plane transform, scale, residual statistics, valid image region, and uncertainty assumptions. `InspectionResultV1` contains model/configuration hashes, anomaly score, masks, measured millimeters, uncertainty interval, quality flags, and separate anomaly/measurement decisions. Never read exact dimensions, masks, or defect IDs during inference.

`im replay --manifest ... --out ...` and `POST /v1/jobs` use the same engine; status/artifact endpoints expose lifecycle and immutable JSON/CSV/HTML reports. SQLite stores jobs and dispositions. Operator review is workflow metadata, never an automatically admitted training label.

## Baseline and measurement rules

Estimate calibration from generated board images with known board coordinates, not from ground-truth camera matrices. Detect plate edges and hole centers, rectify the known plane, and convert coordinates into millimeters. Generate calibration and inspection scenes independently. Reject unsupported nonplanarity, missing reference geometry, excessive reprojection residual, or out-of-region measurements.

Anomaly baselines combine nominal-template residuals, connected components, and hole-count checks. Compare a bounded learned segmentation challenger only after this baseline. For measurement, propagate calibration, corner localization, plane alignment, and scale uncertainties through Monte Carlo trials. These uncertainty models describe simulated sensors, not traceable hardware.

Use a 95% uncertainty interval: pass only when the entire interval lies within specification; fail only when entirely outside; otherwise review. Calibration rejection overrides both decisions. Never convert bounding-box pixels directly into certified millimeters.

## Evaluation and gates

Split 60/20/20 by CAD family and geometry seed before rendering. Keep repeated views, texture variants, defect siblings, and noise variants together. Hold out geometry configurations, lighting ranges, and nuisance combinations. Freeze thresholds on validation and open the test once. Use at least 200 independent test plates, including 100 normal plates; report building-block strata and bootstrap by plate.

Anomaly targets: recall ≥0.90 at false-reject rate ≤0.05 on eligible images, with separate review/rejection rates and all-case results. Measurement targets on simulated admissible cases: absolute error p95 ≤0.15 mm; 95% interval coverage between 90% and 98%; false accepts ≤1% for out-of-tolerance plates; and review rate ≤20%. Report intervals and sample counts; sparse strata remain inconclusive. CPU p95 latency must be ≤2 seconds per 1024×1024 image on a recorded four-core, 16-GB host, excluding rendering.

## Schedule and budget

One portfolio project and one implementation issue are active. Months start at activation, approximately 4.345 weeks each.

| Milestone | Work + reserve | Cumulative hours | Earliest week | Due |
|---|---:|---:|---:|---|
| M1 contracts | 40 + 10 | 50 | 3.125 | Month 1 |
| M2 generator/baselines | 160 + 40 | 250 | 15.625 | Month 4 |
| M3 public replay | 160 + 40 | 450 | 28.125 | Month 7 |
| M4 robustness/value | 160 + 40 | 650 | 40.625 | Month 10 |
| M5 operations/handoff | 120 + 30 | 800 | 50 | Month 12 |

Twenty packages allocate 640 work hours and 160 reserve hours: 20% of total. Initial tasks are ≤12 hours; later epics use 10-hour slices whose estimates replace their parents. Record spend and continue/reduce/stop decisions at milestones.

## Validation, reduction, operations

Compare the workflow with image folders and a dimension table across ten generated inspection scenarios. Target ≥90% correct evidence retrieval and ≥30% faster review. Independent reviewers require separately authorized outreach; demand remains unverified until three qualified reviewers complete the public workflow and two request reuse. No private factory data is necessary.

If measurement gates fail, remove dimensional pass/fail and ship uncertainty exploration plus anomaly review. If anomaly gates fail, retain deterministic hole-count/outline checks or simulation-only workflow. Real production capability requires separately authorized evidence outside this plan; synthetic success cannot clear that gate.

Ship a pinned CPU container, CLI, examples, and static reports. Default to localhost with bounded image sizes, decode limits, path containment, atomic outputs, version logs, retention controls, backup/restore, and calibration/model rollback. Final acceptance requires clean-machine replay, license inventory, uncertainty report, recovery test, and unsupported production claims removed. Stop expansion at week 50.
