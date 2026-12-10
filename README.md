# g.Pangolin uHD EEG Finger Decoding Dataset

Raw ultra-high-density EEG (uHD EEG, 256 channels) recorded from five healthy subjects while they performed individual finger extensions with the dominant hand. The EEG was recorded with the [g.Pangolin](https://www.gtec.at/product/pangolin-ultra-high-density-eeg-emg-ecg-electrode-grids/) uHD EEG grids and a [g.HIamp](https://www.gtec.at/product/ghiamp-high-density-eeg-system/) amplifier (g.tec medical engineering GmbH).

**The data were recorded at the Korea Advanced Institute of Science and Technology (KAIST), Daejeon, South Korea, by the group of Prof. Hyung-Soon Park (Department of Mechanical Engineering), in collaboration with g.tec medical engineering GmbH and Johannes Kepler University Linz.** We gratefully acknowledge KAIST for recording and sharing these data.

## Reference publication

Lee, H. S., Schreiner, L., Jo, S.-H., Sieghartsleitner, S., Jordan, M., Pretl, H., Guger, C., & Park, H.-S. (2022). Individual finger movement decoding using a novel ultra-high-density electroencephalography-based brain–computer interface system. *Frontiers in Neuroscience*, 16, 1009878. https://doi.org/10.3389/fnins.2022.1009878

Article: <https://www.frontiersin.org/journals/neuroscience/articles/10.3389/fnins.2022.1009878>

In the publication, the authors introduce a flexible, adhesive-attached uHD EEG grid with 256 channels (8.6 mm inter-electrode distance) placed over the contralateral sensorimotor cortex. Five healthy subjects performed cued single-finger extensions. Mu (8–12 Hz) and beta (13–25 Hz) band power was used for topographic analysis and for pairwise linear-SVM classification of the fingers (mean accuracy 64.8 ± 6.3 %, best pair middle vs. ring).

## Experimental setup and paradigm

![Experimental setup and paradigm](img/Figure%202.webp)

*Figure 2 of the publication. (A, B) System setup: 16 uHD grids with 16 electrodes each (256 electrodes) connected to a 256-channel g.HIamp. (C) Paradigm: one run consists of a baseline followed by 25 trials (5 per finger), each with a rest period (3–4 s) and an extension period (5 s); 10 runs per subject. (D) Visual cues and avatar hands (left: rest, right: middle-finger extension).*

- **Subjects:** 5 healthy subjects (S1–S5), no prior training. S1 is left-handed, S2–S5 are right-handed. The grids were placed over the contralateral sensorimotor cortex (the first grid starts at Cz).
- **Task:** extension of one finger of the dominant hand (thumb, index, middle, ring, little) as cued on a screen. The movements were executed for real, without real-time feedback.
- **Runs:** 10 runs per subject (about 5 min each, with breaks in between), 25 trials per run, 5 trials per finger, fingers cued in pseudo-random order.
- **Trial timing:** rest period of random length (3–4 s), followed by a 5 s extension period starting at the cue.
- **Hardware:** [g.Pangolin](https://www.gtec.at/product/pangolin-ultra-high-density-eeg-emg-ecg-electrode-grids/) uHD EEG grids with pre-amplifiers (gain 10), 256-channel [g.HIamp](https://www.gtec.at/product/ghiamp-high-density-eeg-system/), g.HIsys Professional (MATLAB/Simulink). Cues and avatar were presented with Unity.
- **Ethics:** approved by the KAIST Institutional Review Board (KH2018-127); all subjects gave written informed consent.

### Example results (subject S2)

![ERD/S topographies and accuracy time course](img/Figure%206.webp)

*Figure 6 of the publication. Mu and beta ERD/S topographies and the classification accuracy time course (index vs. ring) for subject S2. The subject extends a finger at the cue (0 s) and holds it until 5 s.*

## Getting the data

The `.mat` files are not stored in the git repository itself. They are distributed as ZIP files via the **GitHub Releases** of this repository, **one release per subject**:

1. Go to the **Releases** page of this repository and open the release of the subject you are interested in (see the table below).
2. Download the ZIP file of that subject (e.g., `S1.zip`) from the release assets.
3. Extract it. Each ZIP contains one folder named after the subject, so extracting several ZIPs into the same directory yields `S1/`, `S2/`, ….
4. *(Optional)* Verify the download with the SHA-256 checksum listed in the release notes.

| Subject | Handedness | Release | File |
|---|---|---|---|
| S1 | left | [S1-v1.0.0](../../releases/tag/S1-v1.0.0) | `S1.zip` |
| S2 | right | [S2-v1.0.0](../../releases/tag/S2-v1.0.0) | `S2.zip` |
| S3 | right | [S3-v1.0.0](../../releases/tag/S3-v1.0.0) | `S3.zip` |
| S4 | right | [S4-v1.0.0](../../releases/tag/S4-v1.0.0) | `S4.zip` |
| S5 | right | [S5-v1.0.0](../../releases/tag/S5-v1.0.0) | `S5.zip` |

## Repository and ZIP contents

The git repository itself contains only the documentation:

```
.
├── img/                     # Figures 2 and 6 of the publication
├── LICENSE
└── README.md
```

Each release asset (`Sx.zip`) contains the data of one subject together with a copy of the license:

```
Sx.zip
└── Sx/
    ├── LICENSE
    ├── Sx_meta_data.mat
    ├── Sx_run01.mat
    ├── ...
    └── Sx_run10.mat
```

One file per run (`Sx_run01.mat` … `Sx_run10.mat`) plus one meta data file per subject (`Sx_meta_data.mat`). Each run file is roughly 125–130 MB.

## Data format

**The data are fully raw.** They were recorded at **600 Hz** against the ground electrode (GND) placed at the **mastoid**. They are **not re-referenced** and **not filtered**, so expect large DC offsets and slow drifts; apply your own referencing (e.g., common average), filtering and artifact handling. The only processing applied is that the 10× gain of the g.Pangolin pre-amplifier has been compensated, and bad channels have been interpolated (see below). **The unit of the EEG data is µV.**

### Run files (`Sx_runNN.mat`)

Each run file contains one variable, `y`, of size `[258 × N]` (rows × samples), sampled at 600 Hz:

| Row | Content |
|---|---|
| 1 | Time in seconds (starts at 0, step 1/600 s) |
| 2–257 | EEG, 256 channels, in µV (channel order matches `pos` and `bad_ch` in the meta data file) |
| 258 | Trigger: `0` = no event; `1`–`5` = finger extension period, held at the class value for the 5 s extension period (see `class_vec` / `class_names` in the meta data file) |

The trigger value is held for the entire 5 s (3000 samples) extension period, so the cue onset is the first sample at which the trigger changes from `0` to a non-zero value. In `S1_run01.mat`, for example, the run is about 226 s long and contains 25 trigger blocks.

### Meta data file (`Sx_meta_data.mat`)

| Variable | Description |
|---|---|
| `subject` | Subject ID (e.g., `S1`) |
| `fs` | Sampling frequency: **600 Hz** |
| `pos` | `[256 × 3]` 3D electrode coordinates (x, y, z) on an MNI brain |
| `bad_ch` | `[256 × 1]` flag per channel, `1` = channel was bad and has been interpolated |
| `class_vec` | Class values used in the trigger row: `1 2 3 4 5` |
| `class_names` | `Thumb`, `Index`, `Middle`, `Ring`, `Little` (in the order of `class_vec`) |

The cue onset of a trial is the first sample at which the trigger row changes from `0` to a non-zero value (e.g., `find(diff([0 trg]) > 0)` in MATLAB).

## Important notes on the data

- **All 10 runs are provided for every subject**, including S3, for which two runs were rejected in the publication.
- **Bad channels are already interpolated.** Channels flagged in `bad_ch` have been replaced by interpolated signals; the interpolation did not modify any other channel. For ease of use you can use the data as they are, or exclude the flagged channels if you prefer to work with measured signals only.
- In the publication, the data were down-sampled to 200 Hz for preprocessing; the data provided here are at the original 600 Hz.

## Acknowledgments

- **KAIST (Korea Advanced Institute of Science and Technology)**, Department of Mechanical Engineering, for recording and sharing the data; the recordings were supported by the KAIST-funded Global Singularity Research Program for 2022.
- **g.tec medical engineering GmbH** for the uHD EEG hardware and software. Parts of the work were supported by the EU project RHUMBO (H2020-MSCA-ITN-2018-813234).

## License

This dataset is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** license. See the [LICENSE](LICENSE) file or <https://creativecommons.org/licenses/by-nc-sa/4.0/>.

- **Attribution:** credit the source (KAIST and g.tec) and cite the reference publication above.
- **NonCommercial:** the data may not be used for commercial purposes.
- **ShareAlike:** derivative works must be shared under the same license.

Figures 2 and 6 are reproduced from the reference publication (Lee et al., 2022, *Frontiers in Neuroscience*), which is published under the Creative Commons Attribution (CC BY) license, and remain under that license.
