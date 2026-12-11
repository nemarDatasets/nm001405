# A Non-Laboratory Gait Dataset of Full Body Kinematics and Egocentric Vision (Part 2): full-body kinematics and eye-tracking subset

Upstream dataset: **A Non-Laboratory Gait Dataset of Full Body Kinematics and Egocentric Vision (Part 2)** — Figshare+ Version `1` (https://doi.org/10.25452/figshare.plus.21761465.v1, `doi:10.25452/figshare.plus.21761465.v1`, Licence: `CC-BY-4.0`).
Companion publication: Sharma, A., Rai, V., Calvert, M., Dai, Z., Guo, Z., Boe, D., & Rombokas, E. (2023), *Scientific Data* 10:25 (`doi:10.1038/s41597-023-01932-7`, `PMC9837188`).

## Scope of This BIDS Conversion
- **Participants**: 19 college-student participants (`sub-xUD003`..`sub-xUD023`) from Part 2 (Activity 6: unrestricted walking and obstacle navigation in public environments).
- **Converted Time-Series Streams**: 186 recordings totaling **18.9209 hours** across:
  - `motion/*_tracksys-XsensMVN_run-*_motion.tsv` (93 runs): 60 Hz full-body Xsens MVN Awinda 3D segment positions (`m`), velocities (`m/s`), accelerations (`m/s^2`), angular velocities (`rad/s`), and anatomical joint angles (`deg`) parsed from upstream `.mvnx` XML files (calibration T-pose frames and `recDate` timestamps excluded).
  - `beh/*_recording-eyetrack_physio.tsv.gz` (93 runs): Pupil Labs mobile binocular gaze time series (`norm_pos_x`, `norm_pos_y`, `confidence`) from non-junk `exports/*/gaze_positions.csv` with epoch timestamps scrubbed.
- **Omitted Upstream Files**: Raw egocentric world-camera and eye-camera `.mp4` videos (`~200 GB`), proprietary `.mvn` binaries, `.png`/`.jpg` frames, and `pupil/junk/` failed-recording folders remain at `doi:10.25452/figshare.plus.21761465.v1`.

## Ethics
All activities were approved by the Institutional Review Board at University of Washington (STUDY00004707 “Smart Step”).
