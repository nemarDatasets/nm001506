# Neural and visual processing of social gaze cueing in typical and ASD adults

## What this dataset is

BIDS (derivative) fNIRS dataset: Neural and visual processing of social gaze cueing in typical and ASD adults. This deposit contains 51 participant(s); 203 SNIRF recording(s); task(s): humangazecueing, robotgazecueing. Source record: https://datadryad.org/dataset/doi:10.5061/dryad.p5hqbzkt4.
NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

Associated preprint: Parker et al. (2023). Neural and visual processing of social gaze cueing in typical and ASD adults. https://doi.org/10.1101/2023.01.30.23284243
## Dataset type: derivative
- dataset_description.json says DatasetType "derivative" because the release holds oxygenated haemoglobin (HbO) and deoxygenated haemoglobin (HbR) concentration changes, not measured light intensities. The values are those of the release, unchanged.
- Processing not described by the source: neither the repository record nor the files of the release say how these values were produced from the measured intensities. Source format as read by the converter: signal tables.

## Citation and contact

Hirsch, Joy. "Neural and visual processing of social gaze cueing in typical and ASD adults". https://datadryad.org/dataset/doi:10.5061/dryad.p5hqbzkt4. This deposit is a preserving BIDS structure BIDS conversion of that release.

## Source

- Repository: dryad (dryad:10.5061/dryad.p5hqbzkt4)
- Dataset DOI: https://doi.org/10.5061/dryad.p5hqbzkt4
- URL: https://datadryad.org/dataset/doi:10.5061/dryad.p5hqbzkt4
- Creators (repository metadata): Hirsch, Joy
- Publication year: 2023
- Licence stated by the source: CC0-1.0
- Associated paper: doi:10.1101/2023.01.30.23284243 (Neural and visual processing of social gaze cueing in typical and ASD adults) [repository metadata (unknown)]


## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC0-1.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: All participants provided written and verbal informed consent under guidelines and regulations approved by the Yale University Human Investigation Committee (HIC # 1512016895); approved by the Yale University Human Investigation Committee (HIC # 1512016895).


## At a glance

- 51 participant(s); 203 SNIRF recording(s); task(s): humangazecueing, robotgazecueing; device (sidecar): Shimadzu LABNIRS; sampling 8.54701 Hz (conversion is preserving BIDS structure; details in Conversion below).

## Contents of this copy

- Recordings converted: 203 of 203 selected (table files in the release); subjects: 51; total duration: 10.721 h.
- fNIRS recording files found by the census, by format: {'table': 203}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'csv': 347}. They stay available from the source repository.
- Not converted: the eye-tracking exports (SXX/eyetracking/*.csv, Tobii Pro Lab), the 3D optode position files (*_origin.csv, *_other.csv) and one NIRS file of ASD_GC S18 (the earliest of its 5 files) that ASD_GC.csv assigns to no condition.
- Tasks (BIDS task labels): humangazecueing, robotgazecueing.
- Device (census): Shimadzu LABNIRS.
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBO': 26722, 'NIRSCWHBR': 26722, 'MISC': 26722}. channels.tsv units are n/a unless the SNIRF file states a dataUnit or the Data provenance section below gives the unit.

## Participants

- participants.tsv lists the 51 converted subjects. Columns group come from the source participants.tsv or the recording file headers (51 subjects).
- participant_id = cohort + folder number: ASDnn = ASD_GC/data/Snn (autistic adults), TDnn = EyeFollowing/data/Snn (typically developing adults); group column = ASD_GC or EyeFollowing (release folder).
- Preprint (doi:10.1101/2023.01.30.23284243), scope as stated there: 'Twenty ASD adults (Mean age 27±5.9 years; 18 right-handed, 2 left-handed ...) and 30 typically-developed (TD) adults (Mean age 23±4.4 years; 27 right-handed and 3 left)'. The release has 31 TD folders. No per-subject demographics are in the release.

## Conversion

- signal tables were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR/HbT; BIDS types NIRSCWHBO/NIRSCWHBR, HbT as MISC); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- Shimadzu LABNIRS text export per run: row 1 'CH<k>' labels, row 2 'time,flag,mark' then OxyHb/DeoxyHb/TotalHb per channel from the 4th column; time in s; column 'flag' holds the triggers (release README: 'These 4 files are the NIRS data exported into OxyHB, DeOxyHB, and TotalHB information per channel').
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Device | Shimadzu LABNIRS | https://doi.org/10.1101/2023.01.30.23284243 (Parker et al. 2023 medRxiv preprint, the associated article of the Dryad release; full text from the medRxiv source... | Hemodynamic signals are acquired using the whole head fNIRS Shimadzu LABNIRS system located in the Brain Function Laboratory. | paper |
| Hemoglobin unit | mM*cm | https://www.shimadzu.com/an/sites/shimadzu.com.an/files/pim/pim_document_file/brochures/22410/c297-e089.pdf (Shimadzu brochure C297-E089C) | Brochure p.4 "the change in Hb (change in Hb concentration multiplied by the path length) is determined instead"; p.13 axis "Hb concentration fluctuations (mM cm)"; Noah 2015: "total-Hb) concentration changes as ΔoxyHb, ΔdeoxyHb, and ΔtotalHb respectively in an arbitrary unit (μM cm) using the following equations: ΔoxyHb = -1.4887 × Δabs 780 + 0.5970 × Δabs 805 + 1.4847 × Δabs 830" | software-convention |
| Wavelengths (nm) | 780, 805, 830 | https://doi.org/10.1101/2023.01.30.23284243 (Parker et al. 2023 medRxiv preprint, the associated article of the Dryad release; full text from the medRxiv source... | Each emitter transmitted three wavelengths of light, 780, 805, and 830 nm, and each detector measured the amount of light that was not absorbed. | paper |
| Sampling frequency (Hz) | 8.547 or 8.130 (per recording, from the time column) | verification on all 203 converted runs | time column steps: 0.1170 s (min = max, 8.547 Hz) in 80 raw / 80 converted files (44 ASD_GC, 36 EyeFollowing) and 0.1230 s (min = max, 8.130 Hz) in 124 raw / 123 converted files (37 raw / 36 converted ASD_GC, 87 EyeFollowing) | derived-from-data |
| Channel kinds | per channel HbO, HbR, HbT | release README.md | exported into OxyHB, DeOxyHB, and TotalHB information per channel | stated |

- Flag: Hemoglobin unit, Sampling frequency (Hz) not stated by the release or its paper; the value comes from the device specification, a software convention or a test on the data (see Confidence), not from the dataset.
- Sampling frequency (Hz): Preprint: "The temporal resolution of fNIRS signals is 27 ms sampling periods" (the per-channel acquisition period, not the export interval).
- Channel layout: Channel counts from the header rows; preprint: '40 emitters and 40 detectors arranged in a custom matrix, providing a total of 134 acquisition channels per participant'.

## Known issues

- Triggers all have code 1088: the E/R/L event identity is only in the eye-tracking logs of the release (not converted).
- HbT is kept in a second SNIRF data block (/nirs/data2); MNE-Python reads HbO/HbR only.
- Paper/report check, device.sampling_rate_hz: the paper states 37 (doi:10.1101/2023.01.30.23284243, page 33, paragraph 41); the deposited data show 8.13008, 8.54701 (match note: stated as 27 ms sampling periods (= 37 Hz); the release files run at 8.13 or 8.55 Hz). The data were kept as released (raw data are the reference).
- Paper/report check, placement.n_sources: the paper states 40 (doi:10.1101/2023.01.30.23284243, page 33, paragraph 41); the deposited data show 134, 128. The data were kept as released (raw data are the reference).
- Paper/report check, placement.n_detectors: the paper states 40 (doi:10.1101/2023.01.30.23284243, page 33, paragraph 41); the deposited data show 134, 128. The data were kept as released (raw data are the reference).
- Paper/report check, participants.n: the paper states 50 (doi:10.5061/dryad.p5hqbzkt4, record > description (Methods), paragraph 5); the deposited data show 51 (match note: 20 ASD + 30 TD; two female human initiators not counted). The data were kept as released (raw data are the reference).

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.

## Events

- 6293 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Events come from column 2 ('flag') of the NIRS tables, which the release README describes as the trigger column matching the eye-tracking logs ('E', 'R' and 'L' events, repeated 5 times per run; run start 'u' and end 'i'). In the files every trigger has code 1088 (30 per run, in groups of two about 2 s apart) and code 2 marks the first sample, so trial_type cannot tell E/R/L apart; the eye-tracking logs of the release (not converted) label them. Column 3 ('mark') is all zero. Durations n/a.

## Known gaps

- task (humangazecueing / robotgazecueing) is taken from the release file index ASD_GC.csv / EyeFollowing.csv (FileName -> ConditionName); the ASD_GC S12 files are listed there as S12b with the same time stamps.
- runs are numbered in file-time order within each task.
- triggers all carry code 1088 in the NIRS files; their E/R/L identity is only in the eye-tracking logs (not converted).
- two acquisition configurations occur across both cohorts: 128 channels at 0.117 s (8.55 Hz; 44 ASD_GC and 36 EyeFollowing files) and 134 channels at 0.123 s (8.13 Hz; 37 raw / 36 converted ASD_GC and 87 EyeFollowing files); the preprint states '27 ms sampling periods' and '134 acquisition channels per participant'.
- no source/detector table (channel k = k-th triplet); the 3D optode position files are not converted.
- EyeFollowing S02 has 3 runs (release README: a missing fNIRS run for the robot condition); release README: noisy fNIRS data in EyeFollowing S08 (extensive movement).


## Paper and verification

- Paper: https://doi.org/10.1101/2023.01.30.23284243
- Association with this dataset: confirmed (data statement: Dryad record 'Neural and visual processing of social gaze cueing in typical and ASD adults' repeats the preprint's methods / deposit ReferencesA [...]; N: 20 ASD + 30 TD adults / deposit 51 sub-* folders (ASD_GC 20, EyeFollowing 31); task: human and robot gaze cueing / deposit TaskName humangazecueing / robotgazecueing; device: Shimadzu LABNIRS, 780/805/830 nm, 40 emitters + 40 detectors, 134 channels / deposit 134 or 128 channels per file, 8.13 / 8.55 Hz; authors: Parker T.C., Zhang X., Noah J.A., Tiede M., Scassellati B., Kelley M., McPartland J.C., Hirsch J. / deposit Authors: Hirsch, Joy).
- No copy of the paper in this deposit: the licence of the available copy (unknown) does not allow redistribution; citation and short quotes only.
- Agrees (1): placement.n_channels (134).
- Filled in from the paper (3): Manufacturer = Shimadzu in *_nirs.json (203 files) (doi:10.1101/2023.01.30.23284243, page 33, paragraph 41); ManufacturersModelName = LABNIRS in *_nirs.json (203 files) (doi:10.1101/2023.01.30.23284243, page 33, paragraph 41); EthicsApprovals = All participants provided written and verbal informed consent under guidelines and regulations approved by the Yale Univ [...] in dataset_description.json (doi:10.5061/dryad.p5hqbzkt4, record > description (Methods), paragraph 5).
- Stated by the paper, not in the BIDS metadata of this deposit (documented in the preprint, not written into data or participant files) (10): device.wavelengths_nm (780, 805, 830); placement.holder (optode holder cap); placement.regions (whole head (full cortical coverage)); placement.digitized (yes); placement.digitizer (Structure.IO 3D scanner); participants.age_mean (asd: 27; td: 23); participants.age_sd (asd: 5.9; td: 4.4); participants.age_range (18, 40); participants.age_unit (years); participants.population (patients: autism spectrum disorder (adults), adults (typically developed)).
- Disagrees (4): device.sampling_rate_hz: deposit 8.13008, 8.54701, paper 37; placement.n_sources: deposit 134, 128, paper 40; placement.n_detectors: deposit 134, 128, paper 40; participants.n: deposit 51, paper 50. The data were kept; see Known issues.
- Ethics (paper): "All participants provided written and verbal informed consent under guidelines and regulations approved by the Yale University Human Investigation Committee (HIC # 1512016895)" "approved by the Yale University Human Investigation Committee (HIC # 1512016895)" (doi:10.5061/dryad.p5hqbzkt4, record > description (Methods), paragraph 5); consent: "All participants provided written and verbal informed consent under guidelines and regulations approved by the Yale University Human Investigation Committee || Assessment of the ASD participants’ capa [...]".
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- All 203 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.

## Source files not included in this release

The original upstream Dryad files (Shimadzu LABNIRS NIRS text tables, eye-tracking logs, and index CSVs) are not part of this release; only the converted BIDS data are. The exact upstream source is cited in SourceDatasets and in the Source section above.

## Units & Provenance Note
- Hemoglobin concentration changes are stored unchanged from the Shimadzu LABNIRS export without additional rescaling, in mM*cm (concentration x path length, matching the Shimadzu LABNIRS export convention).

## File organization

- `dataset_description.json`, `CHANGES`, `LICENSE`, `README.md`, `participants.tsv`, `participants.json`, `task-humangazecueing_events.json`, `task-robotgazecueing_events.json`: BIDS root metadata, official CC0-1.0 license text, participant table (51 subjects: 20 ASD_GC + 31 EyeFollowing), and shared event definitions.
- `sub-*/nirs/`: Per-subject derivative SNIRF recordings (203 recordings total; 384 or 402 channels per recording at 8.13008 Hz or 8.54701 Hz) with accompanying `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv`, and `*_coordsystem.json`.
- `derivatives/neuralreport/`: Automated NeuralReport quality-control summary (`README.md`, `dataset_description.json`, `report.html`, `summary.json`) generated during curation, not part of the upstream Dryad release.
