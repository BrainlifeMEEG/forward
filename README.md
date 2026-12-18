<h1 align="center">Make Forward Solution</h1>

<p align="center">
  Computes an MEG/EEG forward solution (lead field) with MNE-Python make_forward_solution from the subject's source space, coregistration transform and BEM, or from the fsaverage template when none are given.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.904"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.904-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Computes an MEG/EEG forward solution (lead field) with MNE-Python make_forward_solution from the subject's source space, coregistration transform and BEM, or from the fsaverage template when none are given.**

Takes the channel information and projectors from raw, epoched or evoked data and combines them with a source space, a head-to-MRI transform and a BEM solution in `mne.make_forward_solution`, which computes the lead-field matrix. It saves the forward solution (`fwd.fif`), a sensor-head alignment figure, an HTML report and a `product.json`. Supply the source space, `trans` and BEM all together for a native-anatomy forward model, or none of them to use the fsaverage `oct6` template (no coregistration is fitted, so source locations can be off by several centimetres); an fsaverage source space alone is also accepted. Mixed combinations that pair a template with native anatomy are refused. Use it before computing an inverse solution. It needs at least one of the three sensor-data inputs.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` · `neuro/meeg/mne/epochs` · `neuro/meeg/mne/evoked` · `raw` (tag `source_space`) · `neuro/meeg/mne/trans` · `neuro/meg/fif` |
| **Outputs** | `neuro/meeg/mne/forward-inverse` · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne-freesurfer:1.12.1-7.4.1` |
| **Resources** | 1 CPU · 20 GB memory · 2 h walltime |
| **Requires** | `FS_LICENSE` (optional: this App runs no FreeSurfer binary, so a missing license does not fail the job) |
| **Run it** | [doi.org/10.25663/brainlife.app.904](https://doi.org/10.25663/brainlife.app.904) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `mne` | `neuro/meeg/mne/raw` | one of `mne`, `epo`, `evoked` | Continuous data, used for channel information and projectors. |
| `epo` | `neuro/meeg/mne/epochs` | one of `mne`, `epo`, `evoked` | Epoched data, used for channel information and projectors. |
| `evoked` | `neuro/meeg/mne/evoked` | one of `mne`, `epo`, `evoked` | Evoked (averaged) data, used for channel information and projectors. If several of the three are given, the most processed one is used (evoked > epochs > raw). |
| `output` | `raw` (tag `source_space`) | all three of `output`, `trans`, `fif`, or none | Pre-computed source space (`src.fif`), e.g. from app-source-space-v2. An fsaverage source space alone (without `trans` and `fif`) is also accepted. |
| `trans` | `neuro/meeg/mne/trans` | all three of `output`, `trans`, `fif`, or none | Head-to-MRI coregistration transform (`trans.fif`), e.g. from app-coreg-v2. Must be given together with the BEM. |
| `fif` | `neuro/meg/fif` | all three of `output`, `trans`, `fif`, or none | BEM solution (`bem-sol.fif`), e.g. from app-bem-v2. Must be given together with `trans` and describe the same subject as the source space. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/forward-inverse` (tag `fwd`) | Forward solution (`fwd.fif`). |
| `out_figs` | `generic/image/png` | Sensor-head alignment figure (`alignment.png`: front, left, right and top views), showing the transform actually used and the skin, outer skull and inner skull of the BEM the forward model was computed with (native and template paths). |
| `out_report` | `report/html` | HTML report (`report.html`) holding the four-view alignment figure. |

<details>
<summary><b>Parameters</b> (1)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `mindist` | number | `5` | Minimum distance (mm) of sources from the inner skull surface; sources closer than this, or outside it, are removed. 0 is accepted; a negative or non-numeric value stops the App with an error. Blank or `None`: 5. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.904](https://doi.org/10.25663/brainlife.app.904) and choose your sensor data as `mne` (raw), `epo` (epochs) or `evoked`. For a native-anatomy forward model also choose the source space (`output`), the coregistration transform (`trans`) and the BEM solution (`fif`) built from the same subject; to use the fsaverage template throughout, leave those three empty (all three or none). Set `mindist` if the default is not appropriate and press **Execute**. The forward solution is saved to your project as `neuro/meeg/mne/forward-inverse` (tag `fwd`). The alignment figure and the HTML report are written to `out_figs` and `out_report` but are not registered as outputs of the App on brainlife.io. Check in the report that the sensors sit on the head surface, that the three BEM surfaces are nested and that the source points lie inside the inner skull.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne-freesurfer:1.12.1-7.4.1`).

1. Clone this repository:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/forward.git
   cd forward
   ```

2. Create `config.json` with the paths to your inputs and the parameter (use at least one of `mne`, `epo`, `evoked`; leave `output`, `trans` and `fif` as `""` to use the fsaverage template):

   ```json
   {
       "mne": "/path/to/sub-01_task-example_raw.fif",
       "epo": "",
       "evoked": "",
       "output": "/path/to/source_space/src.fif",
       "trans": "/path/to/coreg/trans.fif",
       "fif": "/path/to/bem/bem-sol.fif",
       "mindist": 5
   }
   ```

3. Run `./main`.

`./main` copies the FreeSurfer license (the file named by `FS_LICENSE`, or the text in `FREESURFER_LICENSE`) to `freesurfer_license.txt` in the working directory (private, git-ignored, removed when the job ends) and binds it into the container. This App does not run a FreeSurfer binary: if neither variable is set, `./main` only prints a note and writes an empty placeholder instead. The repository's own `license.txt` is not touched.

## Configuration Parameters

The inputs (`mne`, `epo`, `evoked`, `output`, `trans`, `fif`) are described under Inputs above; the parameter is:

| key | type | default | description |
|-----|------|---------|-------------|
| `mindist` | number | `5` | Minimum distance (mm) of sources from the inner skull surface; sources closer than this, or outside it, are removed. 0 is accepted; a negative or non-numeric value stops the App with an error. Blank or `None`: 5. |

## Local Testing

With MNE-Python and a 3D rendering backend (PyVista, for the alignment figure) installed and the `brainlife_utils` submodule checked out, `main.py` can also be run directly, without the container:

```bash
# Edit config.json to point "mne"/"epo"/"evoked", "output", "trans" and "fif" at real files, then:
python3 main.py
```

## Technical Details

### Why the three head-model inputs must agree

The source space, `trans` and the BEM must describe the same head. A source space is expressed in its own subject's MRI coordinates, the BEM surfaces are in that same subject's MRI coordinates, and `trans` maps head to that MRI, so mixing a template with native anatomy places the dipoles in a different brain. MNE does not check this and will return a forward solution that completes without error but is anatomically meaningless. The App therefore refuses the combinations it *can* detect: a template source space against a native head model, or the reverse. When all three inputs are connected it cannot verify they come from the same subject, because a BEM solution and a `trans` carry no subject name; instead it reports how many dipoles were discarded as outside the inner skull, which is where such a mismatch shows up.

### How the app decides what to do

`output` (source space), `trans` and `fif` (BEM) are accepted **all together or not at all**. The source space carries the name of the subject it was built from, which is what lets a template source space be told apart from a native one.

| `output` (src) | `trans` | `fif` (BEM) | src subject | What happens |
|---|---|---|---|---|
| given | given | given | any | **Native.** Your anatomy throughout. Best accuracy. |
| not given | not given | not given | - | **Template.** fsaverage `oct6` source space, `trans='fsaverage'`, fsaverage 3-layer BEM. |
| given | not given | not given | `fsaverage` | **Template**, with your own source space (lets you choose the spacing). |
| given | not given | not given | native, e.g. `sub-01` | Error: a native source space against the template head model. |
| not given | given | given | - | Error: a template source space against your native head model. |
| given | given | not given | any | Error: `trans` and BEM must be supplied together. |
| given | not given | given | any | Error: `trans` and BEM must be supplied together. |

Every error names exactly which input to connect. All paths work for **MEG, EEG and MEEG**.

### Native vs template

| | Native | Template |
|---|---|---|
| Source space | yours, from app-source-space-v2 | fsaverage `oct6` |
| Head-MRI transform | fitted by app-coreg-v2 (ICP) | fixed `fsaverage-trans.fif`, **nothing fitted** |
| BEM | yours, from app-bem-v2 | fsaverage 3-layer |
| Needs a FreeSurfer subject? | yes | no |
| Accuracy | best available | locations can be off by **multiple centimetres** |

The template path performs **no coregistration at all**. For MEG this matters more than for EEG: MEG sensor positions come from the recording while the head is fsaverage, and nothing projects them onto the template scalp the way EEG electrodes are projected, so a head-size mismatch goes uncorrected. If the subject's head is small enough that the template scalp would swallow the MEG sensors, `make_forward_solution` raises (`on_inside='raise'`) and the app reports it rather than producing a meaningless solution.

Where digitized head points exist, a middle route is more accurate than the template: run app-coreg-v2, app-bem-v2 and app-source-space-v2 all against an fsaverage FreeSurfer subject, then connect all three. That gives a real ICP fit to the subject's head points while still needing no individual MRI.

### Checks and diagnostics

- The channel types of the loaded data decide whether MEG, EEG or both are used (`meg`/`eeg` of `make_forward_solution`); data with neither stop the App with an error.
- The forward solution is read back with `mne.read_forward_solution` before the App reports success.
- The number of dipoles discarded by the `mindist` test is recorded in `product.json` (as a warning above 20 %).
- If the alignment figure cannot be rendered, or the report cannot be saved, a warning is recorded and the forward solution is kept.

## Limitations

- The fsaverage template is obtained with `mne.datasets.fetch_fsaverage`, which downloads it when it is not already present in the MNE data directory, so the template path may need network access on its first run.
- With a 1-layer BEM (no head surface) the alignment figure shows sensors and source points only.

## Pipeline Position

```
app-source-space-v2  →  src.fif   ─┐
app-coreg-v2         →  trans.fif  ├→  app-forward-v2  →  fwd.fif
app-bem-v2           →  bem.fif   ─┘
epochs / evoked / raw ─────────────┘
```

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Make Forward Solution. brainlife.io App. [doi:10.25663/brainlife.app.904](https://doi.org/10.25663/brainlife.app.904)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)
- Antonio Caulín (https://github.com/AntonioCauAt)
- Maximilien Chaumon (https://github.com/dnacombo)
- Anandapadmanabhan Unnikrishnan (https://github.com/obVdo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
