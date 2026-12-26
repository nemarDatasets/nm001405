[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001405-blue)](https://doi.org/10.82901/nemar.nm001405)

# A Non-Laboratory Gait Dataset of Full Body Kinematics and Egocentric Vision (Part 2)

This BIDS conversion contains raw full-body kinematics and binocular gaze exports from Activity 6, unrestricted walking in public spaces. It covers the 19 participants in Part 2. The other activities and the synchronized video-frame dataset are excluded.

## Source

Sharma et al., *A Non-Laboratory Gait Dataset of Full Body Kinematics and Egocentric Vision (Part 2)*, Figshare+ version 1, CC-BY-4.0. https://doi.org/10.25452/figshare.plus.21761465.v1

The companion paper is Sharma et al. (2023), *A Non-Laboratory Gait Dataset of Full Body Kinematics and Egocentric Vision*, Scientific Data 10, 26. https://doi.org/10.1038/s41597-023-01932-7 (PMC9837188).

## Scope of This BIDS Conversion
- **Participants**: 19 college-student participants (`sub-xUD003`..`sub-xUD023`) from Part 2 (Activity 6: unrestricted walking and obstacle navigation in public environments). Each participant has 3 to 6 runs (1 participant with 3, 5 with 4, 8 with 5, 5 with 6).
- **Recordings**: 93 runs, each converted to two time-series files: one motion file and one gaze file, for **186 recording files** in total. The per-participant `duration_hours` in `participants.tsv` sums to **18.9209 hours** of kinematics and gaze combined. The motion sidecars total 9.5117 hours of `RecordingDuration` and the gaze files contain approximately 9.4091 hours at their listed rates. The two streams overlap in time, so the sum counts concurrent measurements twice.
- **Sessions**: none. Each participant has a single session of runs, and there is no `ses-` level.
- **Converted Time-Series Streams**:
  - `sub-*/motion/*_tracksys-XsensMVN_run-*_motion.tsv` (93 runs): full-body Xsens MVN Awinda 3D segment positions (`m`), velocities (`m/s`), accelerations (`m/s^2`), angular velocities (`rad/s`), and anatomical joint angles (`deg`) parsed from upstream `.mvnx` XML files (calibration frames and `recDate` timestamps excluded).
  - `sub-*/beh/*_recording-eyetrack_physio.tsv.gz` (93 runs): Pupil Labs mobile binocular gaze time series (`norm_pos_x`, `norm_pos_y`, `confidence`) from non-junk `exports/*/gaze_positions.csv` with epoch timestamps scrubbed.
- **Omitted Upstream Files**: Raw egocentric world-camera and eye-camera `.mp4` videos, proprietary `.mvn` binaries, `.png`/`.jpg` frames, and `pupil/junk/` failed-recording folders remain at `doi:10.25452/figshare.plus.21761465.v1`.

## Channels and Sampling Rates
Counts and rates are taken from the sidecars (`*_motion.json`, `*_channels.tsv`, `*_physio.json`).

| Stream | Files | Channels per run | Sampling rate |
|---|---|---|---|
| Motion (Xsens MVN Awinda) | 93 `*_motion.tsv` + `*_channels.tsv` | 342 channels from 23 tracked points | 60.0 Hz in all 93 runs |
| Gaze (Pupil Core, binocular) | 93 `*_physio.tsv.gz` | 3 (`norm_pos_x`, `norm_pos_y`, `confidence`) | 59.3–60.1 Hz (65 runs), 141.5–148.4 Hz (5 runs), 232.8–238.0 Hz (23 runs) |

Motion channel breakdown per run (`*_channels.tsv`):
- `POS` 69 channels (`m`), `VEL` 69 (`m/s`), `ACCEL` 69 (`m/s^2`), `GYRO` 69 (`rad/s`)
- `JNTANG` 66 channels (`deg`): 22 joints × 3 axes

The paper reports 60 Hz for motion and 30 Hz for egocentric vision and gaze. Its synchronized analysis pairs video frames with selected motion samples. This conversion uses the 60 Hz MVNX data and the separate Pupil gaze coordinate exports. The gaze rows occur at the effective rates listed above. Use each run’s `SamplingFrequency` in `*_physio.json` and avoid assuming frame-by-frame alignment with motion or video.

## Interpreting gaze coordinates

The interval [0, 1] spans the world camera image along each axis. The gaze estimates can fall outside the image. Across all 93 runs, 422,999 of 3,529,222 gaze samples (12.0%) have at least one coordinate below 0 or above 1. The observed coordinates range from −100 to 100. These values are retained without clipping.

Of those out-of-frame samples, 71,326 have a confidence score of at least 0.6. For analyses that require a point inside the image, check both `norm_pos_x` and `norm_pos_y` against [0, 1] in addition to any confidence threshold.

## No `*_events.tsv` Files
No `*_events.tsv` tables are included. The recordings are continuous free-walking streams (`RecordingType: "continuous"` in the motion sidecars), and the upstream data has no discrete trials or event markers that were converted. Task structure is therefore given only by the `unstructuredgait` task label and the run index.

## Directory Layout
```
.
├── .bidsignore                       # ignores .nemar/
├── .gitattributes                    # keeps JSON sidecars, participants.tsv and channel TSVs in regular Git
├── .github/workflows/                # BIDS validation on GitHub
├── .gitignore                        # ignores .nemar/
├── .nemar/
│   └── metadata.json                 # NEMAR publication metadata
├── CHANGES                           # version history
├── LICENSE                           # CC-BY-4.0 licence text
├── README.md                         # this file
├── dataset_description.json          # BIDS dataset description
├── participants.json                 # participants.tsv column descriptions
├── participants.tsv                  # one row per participant (19 rows)
├── derivatives/neuralreport/         # recording summary from sidecars (no signal-level QC)
└── sub-xUD003/ … sub-xUD023/         # 19 participant folders, no sessions
    ├── beh/
    │   ├── sub-<ID>_task-unstructuredgait_run-<NN>_recording-eyetrack_physio.tsv.gz
    │   └── sub-<ID>_task-unstructuredgait_run-<NN>_recording-eyetrack_physio.json
    └── motion/
        ├── sub-<ID>_task-unstructuredgait_tracksys-XsensMVN_run-<NN>_motion.tsv
        ├── sub-<ID>_task-unstructuredgait_tracksys-XsensMVN_run-<NN>_motion.json
        └── sub-<ID>_task-unstructuredgait_tracksys-XsensMVN_run-<NN>_channels.tsv
```
The `participants.tsv` table gives run counts for each stream. The task label `unstructuredgait` denotes Activity 6 (unrestricted walking in public places). Run numbers index recordings within a participant.

## Recording summary

[Open the recording summary](derivatives/neuralreport/report.html) for run counts, combined durations and sampling frequencies. The report uses sidecars and `participants.tsv`. NeuralReport does not support signal-level quality checks for these motion and gaze streams.

## Ethics

The companion paper states the following in its Methods section.

> All activities were approved by the Institutional Review Board at University of Washington (STUDY00004707 “Smart Step”).
