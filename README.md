[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001153-blue)](https://doi.org/10.82901/nemar.nm001153)

# Dataset for manuscript "Sleep does not influence schema-facilitated motor memory consolidation"

This BIDS derivative contains 50 polysomnography recordings from Experiment 1 of Reverberi et al., one per participant (76.07 hours in total). The authors digitised the signals at 1000 Hz and released EDF files at 500 Hz. Each EEG sidecar reports the number of samples divided by 500 Hz, including the final sample interval.

The paper reports that 55 people started Experiment 1 and five were excluded from all analyses. The 50 participants here match the final sample size. The recordings cover the monitored episode within the roughly four-hour break between motor task sessions. They do not span the entire break, the motor task sessions or the earlier habituation visit.

The task label `delay` identifies that episode in both groups. The `group` column in `participants.tsv` distinguishes the 25 participants offered a 90-minute nap (`nap`) from the 25 who watched a film for the same period (`no_nap`). The labels describe the assigned conditions, regardless of time asleep.

## File organization

The BIDS directory layout uses one folder per participant. In each `sub-*/eeg/` directory, the task-delay EDF recording is accompanied by an EEG JSON sidecar, a channel table and an event table. At the root, `participants.tsv` and `participants.json` describe group assignment. The shared dictionaries `task-delay_channels.json` and `task-delay_events.json` define the amplitude step and event fields. The quality report is in `derivatives/neuralreport/report.html`.

## Recording
The authors used a Brain Products V-Amp recorder. Each EDF contains 13 signal channels. The channel tables classify six scalp leads (Fz, Cz, Pz, Oz, C3 and C4) and REF2 as EEG, four channels as EOG and two as chin EMG. The paper reports A2 as the recording reference, a forehead ground and a 50 Hz notch filter; it does not say whether the notch is applied to the released files. The paper describes A1 as a backup reference. The EDFs have no channel labelled A1, and the source documentation does not establish whether REF2 corresponds to A1.

### Amplitude resolution

The 16-bit EDF exports have different amplitude steps across channels and recordings. For the seven channels classified as EEG, the step ranges from 0.112 to 4.870 µV per digital count (rounded to three decimals). In each recording at least one EEG channel exceeds 1 µV per count. This affects 247 of the 350 EEG channel traces and limits the interpretation of small voltage changes. The `edf_step` column in each `*_channels.tsv` gives this value for all 13 channels in microvolts per count. To reproduce it, divide the difference between its physical maximum and minimum by the difference between its digital maximum and minimum in the EDF header.

The table counts recordings where the voltage step exceeds 1 µV per count for each EEG channel. Each column covers the same 50 recordings.

| Channel | Fz | Cz | Pz | Oz | C3 | C4 | REF2 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Recordings above 1 µV per count | 45 | 33 | 40 | 29 | 30 | 45 | 25 |

For example, 45 of the 50 Fz traces have a step larger than 1 µV. Check the channel table for the recording of interest before analysing low-amplitude signals.

The authors’ [archive guide](https://zenodo.org/records/7347842/files/README.txt) lists one EDF and one marker text file per participant under “Sleep recordings” in `Experiment 1.zip`. The amplitude steps come from those EDFs. The archive contains 50 EDF files and 100 text files. It provides no higher-precision signal files. Increasing the bit depth of these exports cannot recover the lost resolution.

### Signals near the digital limits

In the first 60 seconds of nine recordings, at least three channels spent more than 20% of their samples within 0.5% of either digital rail. The threshold uses each channel’s full digital range. This can indicate clipping, although proximity to a limit alone does not establish saturation. Inspect these traces before using the opening minute. The original samples are retained.

| Recording | Channels meeting the threshold in the first minute |
| --- | --- |
| sub-N02 | EOGD, EMG1, EMG2 |
| sub-N10 | Cz, C3, REF2 |
| sub-N14 | EOGL, EOGR, EOGD, EMG1 |
| sub-N22 | Cz, Oz, C3, C4, EOGU, REF2 |
| sub-W13 | Cz, Oz, C3 |
| sub-W14 | Cz, Oz, EMG1 |
| sub-W19 | Cz, Oz, C3, EOGU |
| sub-W20 | Cz, Oz, C4, EOGL, EOGU, REF2 |
| sub-W25 | Pz, Oz, EOGD |

## Events
`*_events.tsv` hold the markers of the upstream marker files: CDL (close doors and lights), ODL (open doors and lights) and one experimenter comment. All 50 recordings have an ODL marker; 46 have a CDL marker. The `sample` column counts from zero at 500 Hz. Divide it by 500 to obtain `onset` in seconds.

The door and light markers describe the experimental setting. They do not indicate sleep onset or awakening.

## Conversion
Signal samples were copied without filtering or resampling. The EDF patient, recording and start-date fields were anonymised. Five recordings carry an embedded annotation track; in these the automatic recorder marker `New Segment` was rewritten in lower case, because the capitalised form was flagged as a possible personal name. No other annotation was changed.

## Scope
This conversion includes the 50 Experiment 1 polysomnography recordings and the markers from their accompanying text files. It excludes the Experiment 1 behavioural files, all of Experiment 2 (behavioural data only), the figure data workbook and the identifier correspondence workbook.

## Source
Reverberi S, Dolfen N, van Roy A, Albouy G, King BR. Zenodo, version 1. [Dataset record](https://zenodo.org/records/7347842) · [DOI 10.5281/zenodo.7347842](https://doi.org/10.5281/zenodo.7347842)

Publication: https://doi.org/10.1371/journal.pone.0280591 (preprint: https://doi.org/10.1101/2022.05.11.491461)

## Ethics
The paper links Experiment 1 to OSF registration 7gxm3, *Effect of sleep on schema-mediated motor memory consolidation*. The registration documents the protocol. Zenodo hosts the recordings. Question 12 of the registration identifies the approving body as the local Ethics Committee and gives protocol number B322201525025.

> "Every participant will give written informed consent before participating in this research protocol, which has already been approved by the local Ethics Committee (B322201525025) and will be conducted according to the declaration of Helsinki (2013)."

In the [Participants section of the paper](https://doi.org/10.1371/journal.pone.0280591), the authors confirm that participants gave written consent.

> "All participants gave written informed consent before the start of the study and received compensation for their participation."

## Licence
The [Zenodo record](https://zenodo.org/records/7347842) licenses the data under CC-BY-4.0. See [LICENSE](LICENSE) for the full terms.

## Native 16-bit EDF precision disclosure

The upstream Zenodo deposit (`https://doi.org/10.5281/zenodo.7347842`) distributes native 16-bit EDF files. The EDF files in this repository retain the exact unmodified upstream quantization step sizes (e.g., Fz 3.726 uV, Cz 4.073 uV, Pz 3.056 uV); no upscaling or lossy re-quantization was performed.
