[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001031-blue)](https://doi.org/10.82901/nemar.nm001031)

# The Neural Correlates and Behavioural Development of Response Inhibition across the Transition from Infancy to Toddlerhood: An fNIRS study

## What this dataset is
This is a DERIVATIVE dataset. It does not contain raw continuous fNIRS recordings. Each `*_nirs.snirf` file holds
the block-averaged haemodynamic response of one toddler for one condition (Homer2 `dcAvg` from the authors' `groupResults.mat`).

The OSF project says: "This project contains materials (pre-registration, behavioural coding schemes, figures) that form part of a manuscript by Fiske et al." The fNIRS data shared there are the Homer2 group results file; the processing is described in the paper (doi:10.1162/imag_a_00206).

The source record offers only these processed responses; the raw continuous recordings are not part of it.

## Contents
- 43 participants, 129 files. Task labels (files): baseline (43), control (43), experimental (43).
- Each file is one averaged response of 37.1 s sampled at 10 Hz: HbO, HbR and HbT concentration changes per source-detector channel (channels.tsv labels the unit M, mol/L; the source export does not state a unit and values are of order 1e-6).
- Sidecars declare `RecordingType: epoched` with `EpochLength` equal to the length of the averaged response; the
  events file marks the stimulus onset inside the averaged window as stored in the source.
- Channels excluded upstream are NaN in the source and are kept as NaN here (no value was substituted); 123 of 129 files have at least one such channel, at most 48% of channels in a file.

## Conversion done for NEMAR
Format conversion only: the authors' processed export was written to SNIRF (processed data type 99999) with BIDS sidecars. No filtering, averaging, baseline correction or rescaling.

## Source and licence
- Source record: https://osf.io/j3s7g, licence CC-BY-4.0.
- Record creators: Abigail Fiske; Carina de Klerk; Liam H Collins-Jones; Gaia Scerif; Karla Holmboe.
- Associated paper(s): https://doi.org/10.1162/imag_a_00206, https://doi.org/10.31234/osf.io/w7mkq

## Ethics
The OEEF study is a larger longitudinal study that aims to examine the development of early executive functions in the first years of life (University of Oxford Central University Research Ethics Committee: R57972/RE010). Written informed consent was obtained from the caregivers of all participants before being included in the study. (pmc_efetch:PMC12272267 (doi:10.1162/imag_a_00206))
## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- HbO and HbR are in `/nirs/data1`, ordered by source-detector pair. HbT is in a second data block of the same file (`/nirs/data2`) with the same time vector, because MNE-Python has no channel type for it and reads `/nirs/data1` only. No value was changed.
- All 129 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
