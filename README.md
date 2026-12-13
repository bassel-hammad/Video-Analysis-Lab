# Video Analysis Lab: Overhead vs Rotational Throw, 2D vs 3D

Lab implementation for *Data Acquisition for Training & Movement Science* (TU, Winter 2026/27).

Two participants (HK, MA) each threw a ball with an **overhead** and a **rotational** movement. Every throw was recorded with **2D** and **3D** video analysis, tracking four points: left **wrist**, **elbow**, **shoulder** and the **ball** (50 Hz, metres).

The notebook answers three questions:
1. Which parameters describe the two movements (angles, velocities, angular velocities)?
2. How do overhead and rotational throws differ?
3. How different are 2D and 3D results, and why?

## Contents

| Path | Description |
|---|---|
| [video_analysis_lab.ipynb](video_analysis_lab.ipynb) | The full analysis, with explanations and results |
| [data/](data/) | Raw marker exports (2D and 3D) per participant and movement |
| [data csv/](data%20csv/) | CSV versions of some raw files |
| [results/](results/) | Exported tables: axis mapping, segment lengths, discrete parameters, filtered time series, trial info |
| [figures/](figures/) | All plots, plus 2D/3D stick-figure videos (GIF/MP4) |
| [animations/](animations/) | 2D and 3D throw animations |

## Analysis pipeline

1. **Loading** – parse the raw exports (decimal commas, metadata rows, empty leading frames).
2. **Axis mapping** – correlate 2D vertical with 3D axes; the 2D camera sees the X–Z plane (side view).
3. **Raw ball speed** – first 2D vs 3D comparison before smoothing.
4. **Smoothing** – 2nd-order zero-lag Butterworth low-pass, 8 Hz cut-off chosen by residual analysis.
5. **Release detection** – release is where the push on the ball (acceleration beyond gravity) drops below 15 m/s².
6. **Parameters** – elbow angle and angular velocity, wrist and ball speed, upper-arm and forearm elevation, release values, 2D vs 3D comparison and segment-length (rigidity) check.
7. **Videos** – 2D side view and 3D scene of the arm and ball.
8. **Statistics** – descriptive: per-participant differences, time-normalised curve comparison (RMSD, correlation), Bland–Altman agreement between 2D and 3D.
9. **Discussion and conclusion.**

## Key findings

- **Overhead** throws are driven by elbow extension (peak 555–762 deg/s in 3D); in **rotational** throws the elbow barely moves and the arm swings as a near-rigid unit, yet ball release speed is similar (7–8.5 m/s).
- **2D vs 3D:** ball speed agrees closely; wrist speed and elbow parameters diverge, especially in rotational throws, because the 2D camera loses depth (foreshortening). 3D segment lengths stay within 2–8 % variation, 2D up to 29 %, so 3D is closer to the truth for angles and out-of-plane movement.
- Differences between the movements are 2–8× larger than the 2D–3D discrepancy, so the movement conclusions hold for both methods — except that 2D alone misdescribes the elbow action in the rotational throw.

## Running it

Requires Python 3.13 (or similar) with:

```bash
pip install numpy pandas matplotlib scipy jupyter pillow
```

FFmpeg is needed to write the MP4 videos. Then open `video_analysis_lab.ipynb` and run all cells; outputs are written to `figures/`, `animations/` and `results/`.
