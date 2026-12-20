[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000334-blue)](https://doi.org/10.82901/nemar.nm000334)

Schrag2026Pediatric
===================

SSVEP-based BCI dataset in children and adolescents (Schrag et al. 2026).

Dataset Overview
----------------
  Code: Schrag2026Pediatric
  Paradigm: ssvep
  DOI: 10.21203/rs.3.rs-9347306/v1
  Subjects: 47
  Sessions per subject: 1
  Events: 6.25=1, 10=2, 11.11=3, 14.28=4
  Trial interval: [0.0, 5.0] s
  Runs per session: 2
  File format: XDF

Acquisition
-----------
  Sampling rate: 256.0 Hz
  Number of channels: 16
  Channel types: eeg=16
  Channel names: Fz, F4, F8, C3, Cz, C4, T8, P7, P3, P4, P8, PO7, PO8, O1, Oz, O2
  Montage: standard_1020
  Hardware: g.tec g.GAMMAsys + g.USBamp + g.GAMMAcap
  Software: Unity3D + BCI-Essentials
  Reference: earlobe
  Ground: Fpz
  Sensor type: active
  Line frequency: 60.0 Hz
  Cap manufacturer: g.tec
  Electrode type: wet
  Electrode material: Ag/AgCl gel

Participants
------------
  Number of subjects: 47
  Health status: healthy
  Age: mean=12.6, std=3.9, min=5, max=18
  Gender distribution: female=19, male=28
  BCI experience: naive
  Species: human

Experimental Protocol
---------------------
  Paradigm: ssvep
  Task type: SSVEP-controlled videogame (4-target navigation)
  Number of classes: 4
  Class labels: 6.25, 10, 11.11, 14.28
  Trial duration: 5.0 s
  Study design: Per-subject pipeline: (1) personalization (12 stimuli at 10 Hz, 5 s on / 5 s baseline / pairwise comfort, ~20 sets), (2) online 4-target SSVEP game played twice -- personal stimulus and standard high-contrast stimulus across two themed maps.
  Feedback type: visual
  Stimulus type: flickering visual targets (4-target game)
  Stimulus modalities: visual
  Primary modality: visual
  Synchronicity: synchronous
  Mode: online

HED Event Annotations
---------------------
  Schema: HED 8.4.0 | Browse: https://www.hedtags.org/hed-schema-browser

  6.25
    ├─ Sensory-event
    ├─ Experimental-stimulus
    ├─ Visual-presentation
    └─ Label/6_25

  10
    ├─ Sensory-event
    ├─ Experimental-stimulus
    ├─ Visual-presentation
    └─ Label/10

  11.11
    ├─ Sensory-event
    ├─ Experimental-stimulus
    ├─ Visual-presentation
    └─ Label/11_11

  14.28
    ├─ Sensory-event
    ├─ Experimental-stimulus
    ├─ Visual-presentation
    └─ Label/14_28

Paradigm-Specific Parameters
----------------------------
  Detected paradigm: ssvep
  Stimulus frequencies: [6.25, 10.0, 11.11, 14.28] Hz

Data Structure
--------------
  Trials: 12
  Trials context: Each game session contains ~30-160 movement trials (one per 5 s SSVEP stimulation period). Of these, exactly 12 are ground-truth target events (4 frequencies x 3 predefined target positions, minus skipped events on certain map layouts; see Notes.pdf in the Zenodo deposit). The remaining trials are user-driven movements whose labels are fbCCA classifier outputs, not ground truth -- this loader exposes all classifier-labelled trials with non-empty Selected SPO.

Preprocessing
-------------
  Data state: raw
  Preprocessing applied: False

Signal Processing
-----------------
  Classifiers: fbCCA
  Feature extraction: fbCCA
  Frequency bands: analysis=[3.0, 29.0] Hz

BCI Application
---------------
  Applications: navigation game
  Environment: lab
  Online feedback: True

Tags
----
  Pathology: healthy
  Modality: visual
  Type: perception

Documentation
-------------
  Description: Open-access pediatric SSVEP-BCI dataset: 47 children aged 5-18 performing a personalization pipeline and an online 4-target SSVEP game with both personal and standard stimuli.
  DOI: 10.5281/zenodo.20848097
  Associated paper DOI: 10.21203/rs.3.rs-9347306/v1
  License: CC-BY-4.0
  Investigators: Emily Schrag, Daniel Comaduran Marquez, Adam Kirton, Eli Kinney-Lang
  Senior author: Eli Kinney-Lang
  Institution: University of Calgary
  Country: CA
  Repository: Zenodo
  Data URL: https://doi.org/10.5281/zenodo.20848097
  Publication year: 2026
  Ethics approval: University of Calgary Conjoint Health Research Ethics Board, REB25-0723
  Keywords: SSVEP, BCI, pediatric, children, adolescents, stimulus personalization, comfort, EEG

Ethics
------
  Approved by the University of Calgary's Conjoint Health Research Ethics Board under ID REB25-0723. Informed assent and parental consent were obtained for all participants, and participants/guardians explicitly consented to the sharing of their de-identified data (Schrag et al. 2026, 10.21203/rs.3.rs-9347306/v1).

References
----------
E. Schrag, D. Comaduran Marquez, A. Kirton, and E. Kinney-Lang, "A steady-state visual evoked potential-based brain-computer interface dataset in children and adolescents," Research Square preprint, 2026. DOI: 10.21203/rs.3.rs-9347306/v1

Schrag et al., 2026 SSVEP Pediatric Dataset. Zenodo. DOI: 10.5281/zenodo.19440997
Appelhoff, S., Sanderson, M., Brooks, T., Vliet, M., Quentin, R., Holdgraf, C., Chaumon, M., Mikulan, E., Tavabi, K., Hochenberger, R., Welke, D., Brunner, C., Rockhill, A., Larson, E., Gramfort, A. and Jas, M. (2019). MNE-BIDS: Organizing electrophysiological data into the BIDS format and facilitating their analysis. Journal of Open Source Software 4: (1896). https://doi.org/10.21105/joss.01896

Pernet, C. R., Appelhoff, S., Gorgolewski, K. J., Flandin, G., Phillips, C., Delorme, A., Oostenveld, R. (2019). EEG-BIDS, an extension to the brain imaging data structure for electroencephalography. Scientific Data, 6, 103. https://doi.org/10.1038/s41597-019-0104-8

---
Generated by MOABB 1.8.0dev0 (Mother of All BCI Benchmarks)
https://github.com/NeuroTechX/moabb

## Version 1.1.0 (2026-12-19)

Rebuilt BIDS recordings in lossless IEEE-754 float32 BrainVision (`.vhdr`/`.vmrk`/`.eeg`) format using MOABB develop (`ffc83b78`): Rebuilds all 76 game EEG recordings losslessly as IEEE-754 float32 BrainVision without 1-second EDF/BDF record padding using the current MOABB exporter, stored via git-annex on nemar-s3. Existing `sourcedata/` files and `participants.tsv` entries are preserved; prior v1.0.0 `*_scans.tsv` tables are archived under `sourcedata/scans-1.0.0/`.

## Version 1.2.0 (2026-12-20)

Rebuilt BIDS recordings in lossless IEEE-754 float32 BrainVision (`.vhdr`/`.vmrk`/`.eeg`) format using MOABB develop (`11005f45`): Exported all 47 subjects including personalization runs alongside standard and personal game runs in lossless float32 BrainVision format. Existing `sourcedata/` files and `participants.tsv` entries are preserved; prior v1.1.0 `*_scans.tsv` tables are archived under `sourcedata/scans-1.1.0/`.
