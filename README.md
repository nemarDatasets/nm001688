[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001688-blue)](https://doi.org/10.82901/nemar.nm001688)

# Multi-channel Surface EMG Dataset for Fatigue analysis

Eight-channel surface EMG recordings (200 Hz, 120 s each) from 15 healthy young adult males holding a 6 kg load with the elbow flexed at 90 degrees, converted to BIDS (`emg` datatype). Recordings are raw as deposited, with one device-level note: the Myo armband applies a 50 Hz notch filter before streaming (per the source record and paper).

## Source
- Record: Ebied, A., Awadallah, A. M., Abbass, M. A., El-Sharkawy, Y., "Multi-channel Surface EMG Dataset for Fatigue analysis", Zenodo, 2021-08-12, https://doi.org/10.5281/zenodo.5189275 (version-specific record DOI; licence CC-BY-4.0).
- Companion paper: Ebied et al., "Upper Limb Muscle Fatigue Analysis Using Multi-channel Surface EMG", NILES 2020, https://doi.org/10.1109/NILES50944.2020.9257909.

## Contents
- 15 participants (`sub-01` to `sub-15`, matching upstream `sub1.txt` to `sub15.txt`), one recording each: `sub-NN/emg/sub-NN_task-fatigue_emg.edf`, 8 channels (`EMG1` to `EMG8`), 200 Hz, about 120 s each (24,058 to 24,112 samples, one EDF data record per sample; 0.50 h in total, measured from the files).
- Task `fatigue`: the participant holds a 6 kg load with the elbow flexed at 90 degrees for 120 s (source record and paper).
- Channels: 8 single-differential stainless-steel electrodes of a Myo armband around the forearm, electrode 4 over the pronator teres. The numbering is the same for all participants. `EMG1` to `EMG8` follow the column order of the upstream files.
- Sample values are the integers of the upstream text files (8-bit signed device resolution, stored as 16-bit integers). The source does not document a physical unit, so units are `n/a` in `*_channels.tsv` and the EDF headers (physical dimension left blank); do not read the values as microvolts.
- Participants: the paper states all 15 are healthy males (mean age 21.56 years); only sex is listed in `participants.tsv`.

## What was converted and what was not
Converted: the 15 per-subject text files. Not included: `All_15sub_Data.mat` (the same recordings as one MATLAB file), the paper PDF and the upstream Read ME. All are in the Zenodo record.

## Ethics

Original ethics approval or exemption status is not documented in the sources reviewed (upstream Zenodo record https://doi.org/10.5281/zenodo.5189275 and companion paper Ebied et al., NILES 2020, https://doi.org/10.1109/NILES50944.2020.9257909).


## Licence
CC-BY-4.0, as given by the Zenodo record. See `LICENSE`.
