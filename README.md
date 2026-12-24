# InspectAI — Visual inspection for fabric production

> **Planned project · Documentation only**
> This repository contains the design for a future implementation. All examples are hypothetical. There is no runnable software or measured performance yet.

Locate possible defects in fabric images and let an inspector review each finding before it enters a quality report.

**Industry** — Apparel manufacturing, textile mills and quality assurance

## The problem

An inspector working through a long fabric roll may see hundreds of nearly identical sections. Small marks can span two camera frames. Counting a defect twice can distort a supplier report, while a missed defect can reach the cutting table. A useful inspection tool should preserve the original image and the reason for each decision.

### Who would use it

| User | Decision or task |
| --- | --- |
| Line inspector | Confirm a detected flaw or mark a missed region. |
| Quality supervisor | Review recurring defects by roll and production batch. |
| ML engineer | Inspect false alarms and compare models on held-out rolls. |

## A worked example

Two neighboring frames capture the same broken thread near their shared edge. The proposed detector flags both crops. Use the overlap and roll position to display one candidate with two supporting views. An inspector can split the candidate if the views actually contain two distinct defects.

### First release workflow

1. Ingest a folder of owned or suitably licensed fabric samples and a manifest of roll and frame positions.
2. Annotate a small set of defect types such as stains, holes and broken threads. Include clean fabric.
3. Split by roll before cropping, then train a baseline detector and save its preprocessing settings.
4. Run a simulated line at a fixed frame rate. Project crop detections back onto the original frame.
5. Review suggested regions, add missed findings and export a roll-level inspection sheet.

## Proposed design

Start with an offline training job and a separate inference worker. Save the input manifest and model artifact for each run. Keep detection proposals immutable. Generate confirmed findings from human decisions so a new model never overwrites an inspector's record.

### Technology choices

| Initial stack | Responsibility |
| --- | --- |
| Python and OpenCV | Normalize frames, crop with overlap and restore coordinates. |
| PyTorch and a YOLO detector | Train and compare a small object-detection baseline. |
| FastAPI and PostgreSQL | Serve inspection jobs, annotations and review decisions. |
| React | Let inspectors zoom, confirm, merge and correct regions. |

**Later options.** Compare ONNX Runtime with the original model on the same device. Add a live camera adapter only after file replay and annotation quality are stable.

### Records and interfaces

Use a roll ID, frame offset, image dimensions and camera calibration version to locate a region. A detection holds class, confidence, box and model ID. A finding can reference multiple detections and an inspector decision.

| Proposed interface | Expected behavior |
| --- | --- |
| `POST /rolls/{id}/frames` | Validate frame order and record the source image. |
| `GET /rolls/{id}/review` | List pending regions with nearby frames. |
| `POST /findings` | Save a confirmation, rejection, merge or manually drawn box. |

## Correctness and failure handling

- Missing frames create an inspection gap. Never count unobserved fabric as clean.
- Route blurred or badly exposed images to a separate recapture queue.
- Keep adjacent crops from a single roll in the same dataset partition to prevent leakage.

### Running the first pilot

Replay local images without a production camera. Limit access to source imagery and maintain a record of dataset permissions. Track missing frames, processing backlog and review time. On a model failure, retain frames for manual inspection.

## Implementation plan

1. Define the annotation handbook and double-label a small sample.
2. Build the replay viewer and coordinate conversion tests before training.
3. Train a baseline and add reviewer corrections and overlap handling.
4. Evaluate unseen rolls under lighting changes and prepare a report showing misses as well as detections.

**Outside the first release.** Automatic rejection of material, machinery control and final supplier grading.

## Acceptance tests

| Scenario | Expected outcome |
| --- | --- |
| A defect crosses a crop boundary | The reviewer sees original frame coordinates and can merge duplicates. |
| A frame is missing | The report identifies a gap. |
| A clean patterned roll causes false alarms | Reviewers can reject them without modifying model output. |

### What to measure

Measure recall by defect class, false alarms per inspected length where calibration exists, duplicate findings and inference latency on named hardware. Record sample counts for rare classes.

### Evidence for the first working release

Publish a repeatable setup with sample inputs, the acceptance test results and a short walkthrough of the example above. Include a failure and recovery path. Record the version, environment, workload and limitations alongside any measurements. Update the status at the top when an implementation is available.
