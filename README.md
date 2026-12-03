# GeoBeam

**A tool for individualized post hoc determination of the Beam F3 TMS target**

GeoBeam reconstructs the subject-specific Beam F3 stimulation site over the left dorsolateral prefrontal cortex from structural MRI. All Beam F3 measurements are taken as geodesic (on-surface) distances on the individual scalp of a [SimNIBS](https://simnibs.github.io/simnibs/) head model. GeoBeam returns the 3D coordinates of the target (F3_Beam), a reference point for the coil orientation (Ref_Beam), the cranial distances needed for the Beam F3 formula and, optionally, an individual 10-20 F3 position (F3_Geo) for comparison.

Current version: **0.3.0** (December 2026). See [CHANGELOG.md](CHANGELOG.md) for all changes.

GeoBeam is a research prototype released alongside the paper cited below. It has been tested on the dataset and software environment described there (SimNIBS 4.5 `charm` head models). Use accordingly.

---

> ### ⚠️ Upgrading from v0.2.x
>
> - **Output labels have changed.** File names are unchanged, but the point and distance
>   labels inside the CSV files follow a new, consistent scheme (for example `Beam_F3` →
>   `F3_Beam`, `Ref_Beam_F3` → `Ref_Beam`, `Vertex_Real` → `Cz_Geo`). Scripts that read
>   GeoBeam outputs by label must be updated; see
>   [Migrating from v0.2.x](CHANGELOG.md#migrating-from-v02x) in the changelog.
> - **Fixed: placement of Cz_AP.** Up to v0.2.0, Cz_AP was placed next to the nasion when
>   the SimNIBS Cz lay at or behind the midpoint of the nasion–inion path. This also displaced
>   Cz_Geo, Tr-Tr, F3_Beam and Ref_Beam. To check existing results: in
>   `reference_distances.csv`, `Nz-Cz_AP` and `Iz-Cz_AP` should each be about half of
>   `Nz-Cz_AP-Iz`. Subjects that pass this check get the same F3_Beam and Ref_Beam in v0.3.0,
>   as long as the landmark files written by `charm` have not been edited.
> - **F3_Geo** is now constructed according to the 10-20 system and changes for every subject.
>
> ### ⚠️ Users of v0.1.x
>
> Versions up to and including v0.1.1 also overwrote `measurements/beam_f3_coordinates.csv`
> with the in-real-life (irl) result whenever `x_f3_irl` and `y_f3_irl` were supplied. Fixed
> in v0.2.0; see the [changelog](CHANGELOG.md) for how to check existing output.

---

## Requirements

### Software dependencies

```
numpy
pandas
pyvista
meshio
pygeodesic
pymeshfix
open3d
```

Install with:

```bash
pip install numpy pandas pyvista meshio pygeodesic pymeshfix open3d
```

> **SimNIBS** (tested with SimNIBS 4.5) must be installed separately and used to generate the individual head mesh and EEG position files before running this script. See the [SimNIBS documentation](https://simnibs.github.io/simnibs/) for installation and head mesh generation.

GeoBeam is a single file, `GeoBeam.py`. Download it or clone the repository:

```bash
git clone https://github.com/SeSchramm/GeoBeam.git
```

### Required input files

For each subject, GeoBeam expects a SimNIBS `m2m_*` directory as produced by `charm`:

```
m2m_<subject_id>/
├── <subject_id>.msh                 # SimNIBS head mesh
└── eeg_positions/
    ├── Fiducials.csv                # Nz, Iz, LPA, RPA
    └── EEG10-10_UI_Jurak_2007.csv   # 10-10 positions transformed to the subject (Cz, Fpz, T7, T8 and F3 are used)
```

LPA and RPA serve as approximations of the tragus for the tragus–tragus distance. If you edit the landmarks in `Fiducials.csv` (for example with manually marked positions), all steps use the edited Nz, Iz, LPA and RPA.

---

## Workflow

GeoBeam currently needs two runs per subject, because the Beam F3 formula is evaluated in the external online Beam F3 tool (<https://clinicalresearcher.org/F3/>):

1. **Distances.** Run with `calculate_distances=True` (the default). GeoBeam writes `measurements/reference_distances.csv`, which contains `Tr-Tr` (tragus–tragus), `Nz-Cz_AP-Iz` (nasion–inion) and `Circ` (head circumference) in mm.
2. **Beam F3 tool.** Enter the three distances in the online tool. The tool works in centimetres: divide the distances by 10 before entering them, and multiply the X and Y it returns by 10.
3. **Target.** Run again with `calculate_beam_f3=True`, passing X and Y in mm as `x_f3_geo` and `y_f3_geo`.

GeoBeam does not record which variant of Y (for example adjusted or unadjusted) was entered; keep track of it yourself. The "Calculated X value" printed in step 1 comes from an in-script implementation that is still under development and is not used.

---

## Usage

Run Python from the folder that contains `GeoBeam.py`, or add that folder to your `PYTHONPATH`. Importing the module does not start any computation.

### Single subject

```python
from GeoBeam import main

main(
    mesh_file="/path/to/m2m_sub-001/sub-001.msh",
    m2m_dir="/path/to/m2m_sub-001",
    decimation_factor=0,          # the default (0.9) removes 90% of the mesh; use 0 for final runs
    calculate_distances=True,
    calculate_vertex_Real=True,   # Cz_Geo, required for calculate_beam_f3=True
    calculate_beam_f3=True,
    x_f3_geo=65.9,                # X from the Beam F3 tool, in mm
    y_f3_geo=91.8,                # Y from the Beam F3 tool, in mm
)
```

### Batch processing

`run_all()` processes a range of subjects. `base_path` is the root of your SimNIBS output tree. It must contain one directory per subject, named `<subject_prefix><index>` with a three-digit index (`sub-001`, `sub-002`, ... with the default `subject_prefix="sub-"`), each holding an `m2m_<subject ID>` directory:

```
<base_path>/
├── sub-001/
│   └── m2m_sub-001/
│       ├── sub-001.msh
│       └── eeg_positions/
└── sub-002/
    └── ...
```

```python
from GeoBeam import run_all

subject_coords = {
    'sub-001': {'x_f3_geo': 65.9, 'y_f3_geo': 91.8},
    'sub-002': {'x_f3_geo': 67.2, 'y_f3_geo': 92.1},
}

processed, failed = run_all(
    min_index=1,
    max_index=2,
    base_path="/path/to/BIDS/derivatives/SimNIBS",
    subject_coordinates=subject_coords,
    decimation_factor=0,
    calculate_distances=True,
    calculate_vertex_Real=True,
    calculate_beam_f3=True,
    determine_geo_electrodes=True,
    geo_off_screen=True,
)
```

For other subject IDs, set `subject_prefix`; for example, `subject_prefix="sub-DEP"` processes `sub-DEP001`, `sub-DEP002`, ... `run_all()` returns `(processed, failed)` and prints a summary of any failed subjects at the end, so that a failure partway through a long batch is not lost in the scrollback. Further examples, including subject-specific coordinates mixed with defaults, are at the end of the script.

Subjects are processed independently, so batches can be parallelised by running several Python processes over disjoint index ranges. Each process holds a full scalp mesh in memory, so the practical limit is available RAM rather than core count, particularly with `decimation_factor=0`.

### Key parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `mesh_file` | — | Path to the SimNIBS `.msh` head mesh (`main` only) |
| `m2m_dir` | — | Path to the SimNIBS `m2m_*` directory (`main` only) |
| `base_path` | — | Root of the SimNIBS output tree (`run_all` only, required) |
| `subject_prefix` | `"sub-"` | Prefix of the subject IDs, which are built as `<prefix><index:03d>` (`run_all` only) |
| `min_index`, `max_index` | `1`, `30` | Range of subject indices, inclusive (`run_all` only) |
| `subject_coordinates` | `None` | Per-subject `x_f3_geo`/`y_f3_geo` (and optionally `x_f3_irl`/`y_f3_irl`); subjects not listed use the values passed to `run_all` (`run_all` only) |
| `x_f3_geo` | `None` | X (mm): distance from EB along the EB–T7_MNI path, giving X_Beam |
| `y_f3_geo` | `None` | Y (mm): distance from Cz_Geo along the Cz_Geo–X_Beam path, giving F3_Beam |
| `x_f3_irl`, `y_f3_irl` | `None` | Optional second pair of Beam F3 distances, for example tape-measured in vivo values; gives F3_Beam_irl and Ref_Beam_irl |
| `decimation_factor` | `0.9` | Fraction of the mesh removed by decimation; `0` disables decimation. **Use `0` for final runs**; higher values only speed up test runs |
| `calculate_distances` | `True` | Compute and export the reference distances |
| `calculate_vertex_Real` | `True` | Compute and export Cz_Geo, the Beam F3 vertex. Required when `calculate_beam_f3=True` |
| `calculate_beam_f3` | `False` | Compute and export F3_Beam and Ref_Beam (requires `x_f3_geo` and `y_f3_geo`) |
| `calculate_Cz_AP` | `False` | Export Cz_AP to a separate file (Cz_AP is always computed) |
| `determine_geo_electrodes` | `False` | Compute the individual 10-20 positions including F3_Geo. Together with `calculate_beam_f3=True`, also writes `ref_points_coordinates.csv` and `f3_all_coordinates.csv` |
| `geo_off_screen` | `True` | Save the 10-20 and F3 comparison plots as PNG files instead of opening interactive windows |
| `visualize_beam_f3_plot` | `False` | Render the F3_Beam construction paths |
| `beam_f3_off_screen` | `True` | Save that plot as a PNG file instead of opening an interactive window |
| `visualize_center` | `False` | Save a PNG file of the paths from Cz_AP to Nz, Iz, LPA, RPA, Fpz_MNI and T7_MNI |

The `geo` in `x_f3_geo`/`y_f3_geo` refers to the MRI-derived (geodesic) measurement, not to the `*_Geo` 10-20 positions. Function and argument names such as `calculate_vertex_Real` are kept from earlier versions for compatibility. `visualize_fiducials`, `visualize_plane`, `visualize_perpendicular` and `visualize_nz_fpz` open interactive windows that block until closed; leave them off for batch runs.

---

## Outputs

Files are written to `<m2m_dir>/measurements/` unless noted otherwise. Coordinates (columns `Point, X, Y, Z`) are in the space of the SimNIBS head mesh, in mm.

| File | Written when | Rows |
| --- | --- | --- |
| `reference_distances.csv` | `calculate_distances=True` | `Tr-Tr`, `LPA-Cz_AP`, `RPA-Cz_AP`, `Nz-Cz_AP-Iz`, `Nz-Cz_AP`, `Iz-Cz_AP`, `Circ`, `R1`, `R2`, `Cz_Geo-LPA`, `Cz_Geo-RPA`, `Cz_Geo-Iz`, `Cz_Geo-Nz`, `Cz_Geo-Cz_MNI`, `Cz_Geo-Cz_AP` (mm) |
| `vertex_real_coordinates.csv` | `calculate_vertex_Real=True` | `Cz_Geo`, `Cz_AP`, `LPA`, `RPA` |
| `vertex_real_distances.csv` | `calculate_vertex_Real=True` | `LPA_to_Cz_Geo`, `Cz_Geo_to_RPA` (mm) |
| `Cz_AP_coordinates.csv` | `calculate_Cz_AP=True` | `Cz_AP` |
| `beam_f3_coordinates.csv` | `calculate_beam_f3=True` | `F3_Beam`, `Ref_Beam` |
| `f3_coordinates.csv` | `calculate_beam_f3=True` | `F3_Beam` (legacy file name, kept for compatibility) |
| `beam_f3_irl_coordinates.csv` | `x_f3_irl` and `y_f3_irl` supplied | `F3_Beam_irl`, `Ref_Beam_irl` |
| `geo_electrodes_coordinates.csv` | `determine_geo_electrodes=True` | `Nz`, `Iz`, `LPA`, `RPA`, `Cz_Geo`, `Fpz_Geo`, `Fz_Geo`, `Pz_Geo`, `Oz_Geo`, `T7_Geo`, `C3_Geo`, `T8_Geo`, `Fp1_Geo`, `F7_Geo`, `P7_Geo`, `O1_Geo`, `F8_Geo`, `F3_Geo` |
| `geo_electrodes_distances.csv` | `determine_geo_electrodes=True` | Lengths of the curves used for the 10-20 construction (mm) |
| `ref_points_coordinates.csv` | `determine_geo_electrodes=True` and `calculate_beam_f3=True` | `Ref_MNI`, `Ref_Geo`, `Ref_Beam`, `Ref_Beam_irl` |
| `f3_all_coordinates.csv` | `determine_geo_electrodes=True` and `calculate_beam_f3=True` | `F3_MNI`, `F3_Geo`, `F3_Beam`, `F3_Beam_irl`, `Ref_MNI`, `Ref_Geo`, `Ref_Beam`, `Ref_Beam_irl` |

Rows ending in `_irl` appear only when `x_f3_irl` and `y_f3_irl` are supplied.

Images:

| File | Written when |
| --- | --- |
| `<m2m_dir>/visualizations/cz_and_vertex_paths.png` | `calculate_vertex_Real=True` |
| `<m2m_dir>/visualizations/center_paths.png` | `visualize_center=True` |
| `measurements/beam_f3_paths.png` | `visualize_beam_f3_plot=True` with `beam_f3_off_screen=True` |
| `measurements/geo_electrodes_visualization.png` | `determine_geo_electrodes=True` with `geo_off_screen=True` |
| `measurements/f3_comparison.png` | `determine_geo_electrodes=True` and `calculate_beam_f3=True` with `geo_off_screen=True` |

### Point labels

| Label | Meaning |
| --- | --- |
| `Nz`, `Iz`, `LPA`, `RPA` | Landmarks from `Fiducials.csv`; LPA and RPA approximate the tragus |
| `Cz_MNI`, `Fpz_MNI`, `T7_MNI`, `T8_MNI`, `F3_MNI` | Positions from `EEG10-10_UI_Jurak_2007.csv` (SimNIBS template positions transformed from MNI space to the subject), labelled `Cz`, `Fpz`, `T7`, `T8`, `F3` in that file |
| `EB` | Eyebrow-level midline point where the head circumference starts: on the Nz–Fpz_MNI path, two thirds of the way from Nz |
| `Cz_AP` | Midpoint of the Nz–Cz_MNI–Iz path |
| `Cz_Geo` | Beam F3 vertex: midpoint of the LPA–Cz_AP–RPA path (`vertex_Real` in the code) |
| `X_Beam` | Point at distance X from EB along the EB–T7_MNI path |
| `F3_Beam` | Beam F3 target: point at distance Y from Cz_Geo along the Cz_Geo–X_Beam path |
| `Ref_Beam` | Reference point for the coil orientation of F3_Beam (see Method summary) |
| `F3_Beam_irl`, `Ref_Beam_irl` | The same for the distances `x_f3_irl`, `y_f3_irl` |
| `Fpz_Geo` … `F3_Geo` | Individual 10-20 positions (see Method summary) |
| `Ref_MNI`, `Ref_Geo` | Reference points for F3_MNI and F3_Geo |

Distances: `Tr-Tr` = LPA–Cz_AP–RPA; `Nz-Cz_AP-Iz` = nasion–inion; `Circ` = EB–T7_MNI–Iz–T8_MNI–EB; `R1` = Cz_AP–Fpz_MNI and `R2` = Cz_AP–T7_MNI, used by the in-script X calculation under development.

---

## Method summary

1. **Scalp surface.** The scalp (gmsh physical group 5) is extracted from the SimNIBS head mesh, optionally decimated and repaired with PyMeshFix, with Open3D Poisson reconstruction as a fallback for severely damaged meshes.
2. **Geodesics.** All surface distances and paths are exact geodesics on the triangulated scalp, computed with [pygeodesic](https://github.com/mhogg/pygeodesic). Landmarks are snapped to the nearest mesh vertex.
3. **Cz_AP.** The midpoint of the Nz–Cz_MNI–Iz path.
4. **Cz_Geo.** The midpoint of the LPA–Cz_AP–RPA path, used as the Beam F3 vertex.
5. **Reference distances.** Tr-Tr, Nz-Cz_AP-Iz and Circ, computed geodesically as input for the Beam F3 tool. EB lies on the Nz–Fpz_MNI path, two thirds of the way from Nz.
6. **F3_Beam.** X_Beam lies at distance X from EB along the EB–T7_MNI path; F3_Beam lies at distance Y from Cz_Geo along the path from Cz_Geo to X_Beam.
7. **Ref_Beam.** The point on the Nz–Cz_Geo path at which the path from F3_Beam meets it at 45°, anterior to the target. Together with F3_Beam it defines the coil orientation axis (for example SimNIBS `pos_ydir`). Ref_MNI and Ref_Geo are found the same way for F3_MNI and F3_Geo.
8. **F3_Geo (optional).** Individual 10-20 positions following the UI 10/20 definitions (Jurcak et al. 2007), built on Cz_Geo. Fpz_Geo, Fz_Geo, Pz_Geo and Oz_Geo lie at 10, 30, 70 and 90% of the Nz–Cz_Geo–Iz path from Nz; T7_Geo, C3_Geo and T8_Geo at 10, 30 and 90% of the LPA–Cz_Geo–RPA path from LPA. On the left 10% curve (the scalp section in the plane through Fpz_Geo, T7_Geo and Oz_Geo), Fp1_Geo and F7_Geo lie at 1/5 and 3/5 of Fpz_Geo–T7_Geo, and P7_Geo and O1_Geo at 2/5 and 4/5 of T7_Geo–Oz_Geo; F8_Geo lies at 3/5 of Fpz_Geo–T8_Geo on the right 10% curve. F3_Geo lies halfway from F7_Geo to Fz_Geo on the scalp section in the plane through F7_Geo, Fz_Geo and F8_Geo. Because Cz_Geo is kept as the vertex, it need not lie at exactly 50% of either the midline or the coronal line; compare the segment lengths in `geo_electrodes_distances.csv`. A warning is printed if a plane-section curve is more than 10% longer than the geodesic between its ends, which happens when the plane runs over an irregularity such as an ear.

For full methodological details, validation results and clinical context, refer to the accompanying paper.

---

## Known limitations

- X and Y still have to be computed with the online Beam F3 tool (see [Workflow](#workflow)).
- `decimation_factor` defaults to 0.9 in `main()`; pass `decimation_factor=0` for final runs, as in all examples.
- The console message "No scalp cells found with gmsh:physical=1" names tag 1, although tag 5 is searched.
- Tested only with SimNIBS 4.5 `charm` head models.

---

## Version history

See [CHANGELOG.md](CHANGELOG.md). Tags mark the released versions: `v0.1.1` is the state of the code released alongside the preprint, `v0.2.0` fixed the overwriting of `beam_f3_coordinates.csv`, and `v0.3.0` introduced consistent labels, fixed Cz_AP and changed the construction of F3_Geo.

---

## Citation

If you use this code in your work, please cite the accompanying paper:

> Schramm S, Ten Pas J, Calabrò D, Jakubetz J, Szillat M, Koti J, Huang M, Kim SH, Woletz M, Kirschke J, Hedderich DM, Sollmann N, Tik M, Vogelmann U. Post Hoc Localization of Beam F3 Stimulation Targets: An MRI-Derived Geodesic Approach for Refined TMS E-Field Simulations. *medRxiv* 2026. <https://doi.org/10.64898/2026.06.21.26356164> *[Preprint; journal reference to be added upon publication.]*

Please also cite the underlying method and libraries:

- **Beam F3 method**: Beam et al., *Brain Stimulation* 2009
- **SimNIBS**: Saturnino et al., *Brain and Human Body Modeling* 2019
- **pygeodesic**: Hogg & Kaszynski, [github.com/mhogg/pygeodesic](https://github.com/mhogg/pygeodesic)
- **EEG 10-10 positions**: Jurcak et al., *NeuroImage* 2007

---

## License

Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0). See [LICENSE.md](LICENSE.md) for details.
