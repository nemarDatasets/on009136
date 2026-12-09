[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.on009136-blue)](https://doi.org/10.82901/nemar.on009136)

# Real-World Multiactivity EEG-IMU Dataset

EEG and head motion recorded from 20 participants during a sitting or standing baseline and six movement tasks (straight walking, curved walking, head shaking, head nodding, picking up an object, and stair climbing and descending), each at a slow and a fast speed, with an auditory oddball task. The EEG comes from a dry-electrode headset with a built-in accelerometer, the head motion from a six-axis IMU.

The methods, file names and processing are described in the paper: Zhu X, Shih H, Lu C, Jian M, Wu YC, Jung T-P. Real-World Multiactivity EEG-IMU Dataset for Motion Artifact Removal and Classification Research.

## Folders

- `sub-XX/eeg/`: EEG (BrainVision) and events of each segment.
- `sub-XX/motion/`: head IMU data of each segment.
- `sourcedata/`: the original recordings, XDF files and IMU text files. The recording dates were removed from the headers of the IMU text files and from the marker strings of the XDF files; in these strings, the Unix times (`system_time`, `offset` and the audio markers) are shifted by a whole number of days per participant.
- `derivatives/clean/`: cleaned EEG of the movement segments; see its README.
- `derivatives/eeg_text/`: the raw EEG as tab-separated text; see its README.

`missing_recordings.tsv` lists the recordings that were not made, and `anomalies.tsv` the segments whose IMU data are not usable. Notes on single segments are in their `_eeg.json` and `_motion.json`.
