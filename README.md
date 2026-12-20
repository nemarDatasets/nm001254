[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001254-blue)](https://doi.org/10.82901/nemar.nm001254)

# Kymata-SOTO: Russian Native Conversation MEG and EEG Subset

BIDS raw concurrent MEG (306 channels) + EEG (70 channels) dataset of 15 native Russian-speaking adults listening to spontaneous Russian conversational podcast speech (*BiBi Seva* BBC Russian excerpt), curated from the Russian cohort of Kymata-SOTO (https://osf.io/qdzgh/, HuggingFace mirror https://huggingface.co/datasets/neukym/kymata-soto, published in Scientific Data https://doi.org/10.1038/s41597-026-06579-8).

## Cohort and Recording Details
- **Participants**: 15 native Russian-speaking adults (`sub-R1`..`sub-R15`; 7 male, 8 female, aged 18-30 years reported at cohort level; individual structural MRIs were omitted upstream per consent terms).
- **Modalities & Hardware**: 306-channel Elekta Neuromag Vectorview MEG + 70-channel Ag-AgCl EEG cap + 2 EOG + 1 ECG + 3 trigger + 13 misc channels, sampled at 1000.0 Hz (`PowerLineFrequency`: 50.0 Hz), with Elekta `acq-calibration` (`sss_cal_vectorview.dat`) and `acq-crosstalk` (`ct_sparse_vectorview.fif`).
- **Sessions & Runs**: 45 `.fif` recordings (15 emptyroom baselines + 30 speech listening runs, 2 runs per participant), totaling 8.08 hours (484.8 min).
- **Stimuli**: Russian audio podcast (`stimuli/audio/stimulus.wav`), word/phoneme MFA alignments, and visual CIEXYZ dynamic dot-field color logs (`stimuli/visual/`). Large raw PNG frame archive (`frames.zip`) from the parent repository was excluded.

## Curation and De-identification Fixes Applied
- Corrected upstream `"License": "CC0"` mismatch in `dataset_description.json` to `CC-BY-4.0` matching OSF (`10.17605/OSF.IO/QDZGH`), HuggingFace card, and Scientific Data article.
- Fixed upstream `TaskName: "0"` to explicit `"ru"` and `"emptyroom"` and linked `AssociatedEmptyRoom`.
- Moved `sub-R6/*` into canonical `sub-R6/meg/`, generated missing `sub-R1_task-emptyroom_run-0_meg.json`, replaced OSF HTTP-500 corrupted `sub-R5_task-ru_run-2_channels.tsv` from matching `sub-R5_task-ru_run-1_channels.tsv` (321 identical channels verified in `.fif`), and placed Elekta calibration/crosstalk files at `sub-R*/meg/sub-R*_acq-{calibration,crosstalk}_meg.*`.
- Stripped all internal FIFF `subject_info` (birthdays/lab IDs), `experimenter`, `proj_name`, and shifted measurement dates via MNE `anonymize` (preserving `orig_format=int`).

## Ethics
From doi:10.1038/s41597-026-06579-8 (Methods): Written, informed consent was collected for all participants, and they were paid for their participation. The studies were approved by the Cambridge Psychology Research Ethics Committee (CPREC; approvals PRE.2010.46 and PRE.2018.101 respectively).

## Derivatives
- `derivatives/neuralreport/`: Sanitized NeuralReport QC suite (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
