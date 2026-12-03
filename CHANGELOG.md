# Changelog

All notable changes to GeoBeam are documented here.

## [0.3.0] — 2026-12

Consistent point labels in all outputs (**breaking** for scripts that read output files by
row label), a fix for the placement of Cz_AP, and F3_Geo constructed according to the 10-20
system. The Beam F3 computation itself is unchanged. File names, function names and argument
names are unchanged.

### Fixed

**Cz_AP was placed close to the nasion when the SimNIBS Cz lies at or behind the midpoint of
the nasion–inion path (affects v0.1.0 to v0.2.0).**

`find_Cz_AP()` places Cz_AP on the longer of the two segments Nz–Cz_MNI and Cz_MNI–Iz, at half
the total Nz–Cz_MNI–Iz length from the segment's outer end (Nz or Iz). PyGeodesic returns each
path from the target back to the source, so the Nz–Cz_MNI segment started at Cz_MNI rather than
at Nz. Whenever that segment was the longer one, the half-length was measured from Cz_MNI and
Cz_AP ended up close to Nz. Cz_Geo, Tr-Tr, F3_Beam and Ref_Beam were displaced accordingly, or
the Beam F3 step failed. When the SimNIBS Cz lies in front of the midpoint, the other segment is
used, and that branch was correct.

*How to check existing output.* In `reference_distances.csv`, `Nz-Cz_AP` and `Iz-Cz_AP` should
each be close to half of `Nz-Cz_AP-Iz`. For an affected subject, `Nz-Cz_AP` is much shorter
than `Iz-Cz_AP`. The console output of earlier versions also printed
`Nz-Cz_AP path is longer, placing Cz_AP on this path...` for affected subjects.

*Unaffected subjects.* Cz_AP, Cz_Geo, the reference distances, F3_Beam and Ref_Beam are
identical to v0.2.0, provided that Nz and Iz are the same in both SimNIBS position files (see
*Landmarks* below).

*Fix.* Paths are now oriented explicitly before distances are measured along them (new helper
`orient_path_from()`).

### Changed

**Point labels (breaking).** Every point and path now carries one label in output files,
plots and console messages: `_MNI` for SimNIBS positions, `_Beam` for the Beam F3 procedure and
`_Geo` for the individual 10-20 construction. For example, `Vertex_Real` is now `Cz_Geo`,
`Off_Mid_F3` is `X_Beam`, `Beam_F3` is `F3_Beam`, `Ref_Beam_F3` is `Ref_Beam`, and the SimNIBS
positions are `Cz_MNI`, `Fpz_MNI`, `T7_MNI`, `T8_MNI` and `F3_MNI`. The README contains a
glossary. Function and argument names are unchanged (for example `find_vertex_Real()`,
`calculate_vertex_Real`, `x_f3_geo`). See [Migrating from v0.2.x](#migrating-from-v02x).

**Landmarks.** Nz, Iz, LPA and RPA are now read from `eeg_positions/Fiducials.csv` throughout.
Previously, Nz and Iz were taken from `EEG10-10_UI_Jurak_2007.csv` in several functions
(Cz_AP, reference distances, EB, Ref_Beam). In unedited `charm` output both files contain the
same Nz and Iz, so results do not change; you can confirm this for a subject by comparing the
Nz and Iz rows of the two files. If `Fiducials.csv` has been edited, for example with manually
marked landmarks, all steps now consistently use the edited positions.

**F3_Geo and the individual 10-20 positions.** `determine_electrodes_geo()` now follows the
10-20 construction of the UI 10/20 definitions (Jurcak et al. 2007), built on the existing
Cz_Geo: midline Nz–Cz_Geo–Iz and coronal line LPA–Cz_Geo–RPA as geodesics through Cz_Geo,
10% curves as scalp sections in the planes through Fpz_Geo, T7_Geo (or T8_Geo) and Oz_Geo, and
F3_Geo halfway from F7_Geo to Fz_Geo on the scalp section in the plane through F7_Geo, Fz_Geo
and F8_Geo. Previously, Fp1_Geo, F7_Geo, T3_Geo, T5_Geo and O1_Geo were placed on the
eyebrow-level half circumference through the SimNIBS T7, C3_Geo midway between Cz_Geo and
T3_Geo, and F3_Geo where the loci equidistant to Fp1_Geo/C3_Geo and to Fz_Geo/F7_Geo meet.
F3_Geo, Ref_Geo and all other `*_Geo` positions therefore change for every subject; v0.2.x
values are superseded. `T3_Geo` is now `T7_Geo` and `T5_Geo` is `P7_Geo`; `Oz_Geo`, `T8_Geo`,
`F8_Geo`, `LPA` and `RPA` were added to `geo_electrodes_coordinates.csv`, and `EB` and the
SimNIBS `T7` were removed from it. `geo_electrodes_distances.csv` now lists the lengths of the
curves used. A warning is printed when a plane-section curve is more than 10% longer than the
geodesic between its ends, which indicates that the plane runs over an irregularity such as an
ear.

**`run_all()`.** New optional argument `subject_prefix` (default `"sub-"`). Subject IDs are
built as `f"{subject_prefix}{index:03d}"`, so `subject_prefix="sub-DEP"` processes
`sub-DEP001`, `sub-DEP002`, ... The default reproduces the previous behaviour.

**Visualisation.** The RPA–Cz_AP path is now drawn in `cz_and_vertex_paths.png` (a key
mismatch had kept it out), and the combined nasion–inion display path now runs
Nz → Cz_AP → Iz.

**Comments and examples.** Comments that contradicted the code were corrected; the executed
Beam F3 code is unchanged. EB lies on the Nz–Fpz_MNI path two thirds of the way from Nz (one
third measured from Fpz_MNI); X is measured from EB along the EB–T7_MNI path and Y from Cz_Geo
towards X_Beam. The example calls at the end of the script now pass `base_path` and
`calculate_vertex_Real=True`. An `if __name__ == "__main__":` block was added for running the
script directly; importing the module never starts a computation.

### Added

- `plane_section_arc()`: the scalp curve in the plane through three points, running from the
  first via the third to the second point (numpy only). Used for the 10-20 construction.
- `orient_path_from()`: orders a geodesic path so that it starts at a given end.

### Migrating from v0.2.x

Rerun all subjects with v0.3.0. For subjects not affected by the Cz_AP defect, F3_Beam and
Ref_Beam should reproduce exactly; a difference flags an affected subject or an edited
`Fiducials.csv`. Update any script that reads GeoBeam outputs by row label:

| File | v0.2.x | v0.3.0 |
| --- | --- | --- |
| `beam_f3_coordinates.csv` | `Beam_F3`, `Ref_Beam_F3` | `F3_Beam`, `Ref_Beam` |
| `f3_coordinates.csv` | `F3` | `F3_Beam` |
| `beam_f3_irl_coordinates.csv` | `Beam_F3_irl`, `Ref_Beam_F3_irl` | `F3_Beam_irl`, `Ref_Beam_irl` |
| `vertex_real_coordinates.csv` | `Vertex_Real` | `Cz_Geo` |
| `vertex_real_distances.csv` | `LPA_to_Vertex_Real`, `Vertex_Real_to_RPA` | `LPA_to_Cz_Geo`, `Cz_Geo_to_RPA` |
| `reference_distances.csv` | `Vertex_Real-LPA`, `Vertex_Real-RPA`, `Vertex_Real-Iz`, `Vertex_Real-Nz`, `Vertex_Real-Cz`, `Vertex_Real-Cz_AP` | `Cz_Geo-LPA`, `Cz_Geo-RPA`, `Cz_Geo-Iz`, `Cz_Geo-Nz`, `Cz_Geo-Cz_MNI`, `Cz_Geo-Cz_AP` |
| `ref_points_coordinates.csv` | `Ref_F3_csv`, `Ref_F3_geo`, `Ref_Beam_F3`, `Ref_Beam_F3_irl` | `Ref_MNI`, `Ref_Geo`, `Ref_Beam`, `Ref_Beam_irl` |
| `f3_all_coordinates.csv` | `F3_csv`, `F3_Geo`, `Beam_F3`, `Beam_F3_irl` and the reference points as above | `F3_MNI`, `F3_Geo`, `F3_Beam`, `F3_Beam_irl` and the reference points as above |
| `geo_electrodes_coordinates.csv` | `Vertex_Real`, `T3_Geo`, `T5_Geo`, `EB`, `T7`, ... | `Cz_Geo`, `T7_Geo`, `P7_Geo`, ... (new set, see above) |
| `geo_electrodes_distances.csv` | `Half_Circ_Geo`, `Nz_Vertex_Real_Iz`, `dist_eb_t7`, `dist_t7_iz` | Lengths of the 10-20 curves (`Nz-Cz_Geo-Iz`, `LPA-Cz_Geo-RPA`, ...) |

The other rows of `reference_distances.csv` (`Tr-Tr`, `Nz-Cz_AP-Iz`, `Circ`, ...) are unchanged.
The keys of the path dictionaries returned by `main()` follow the new labels as well (for
example `"LPA-Vertex"` is now `"LPA-Cz_Geo"` and `"Nz-Cz"` is `"Nz-Cz_MNI"`).

### Known issues (unchanged in this release)

- `decimation_factor` defaults to 0.9 in `main()` and `extract_scalp_from_simnibs()`, which
  removes 90% of the mesh. Pass `decimation_factor=0` for final runs, as in all examples.
- The console message "No scalp cells found with gmsh:physical=1" names tag 1, although tag 5
  is searched.
- X and Y still have to be computed with the online Beam F3 tool. The X value printed by
  `calculate_reference_distances()` comes from an implementation under development and is not
  used.

## [0.2.0] — 2026-08

### Fixed

**`beam_f3_coordinates.csv` was overwritten with the Beam_F3_irl result (affects v0.1.0 and v0.1.1).**

`calculate_beam_f3_coordinates()` wrote `measurements/beam_f3_coordinates.csv`
itself, using hard-coded row labels `Beam_F3` and `Ref_Beam_F3`. Because `main()`
calls that function twice — once with `x_f3_geo`/`y_f3_geo` and again with
`x_f3_irl`/`y_f3_irl` — the second call silently overwrote the file produced by
the first. The result was a file containing the **in-real-life (irl) coordinates
labelled as the geodesic (geo) coordinates**, with nothing to indicate the
substitution.

*Who is affected.* Only runs in which **both `x_f3_irl` and `y_f3_irl` were
supplied**. Runs using `x_f3_geo`/`y_f3_geo` alone call the function once and are
unaffected. Note that the batch example in the README passed `x_f3_irl` and
`y_f3_irl`, so users following that example are affected.

*How to check existing output.* `f3_coordinates.csv` is written before the irl
calculation runs and therefore still holds the correct geo coordinates. For an
affected subject, `f3_coordinates.csv` and `beam_f3_coordinates.csv` will
disagree. Comparing file modification times also works: an affected
`beam_f3_coordinates.csv` is newer than or equal in age to
`beam_f3_irl_coordinates.csv`.

*Unaffected outputs.* `f3_all_coordinates.csv` and `ref_points_coordinates.csv`
are assembled from in-memory variables rather than re-read from disk, and are
correct. `beam_f3_irl_coordinates.csv` and `f3_coordinates.csv` are also correct.
If your analysis drew Beam_F3 coordinates from `f3_all_coordinates.csv`, your
results are unaffected.

*Fix.* All CSV export is now performed by the caller, which knows which variant
it is holding. `calculate_beam_f3_coordinates()` no longer writes files.

### Changed

- `run_all()` now requires an explicit `base_path` argument instead of a
  hard-coded path inside the function body, and returns `(processed, failed)`.
  It prints a summary listing every failed subject, so that a subject failing
  partway through a long batch is not lost in the scrollback.
- The Beam_F3 path visualisation in `main()` is now optional and off by default,
  controlled by `visualize_beam_f3_plot`. Previously it opened an interactive
  window on every subject, blocking batch processing until closed manually.
  `visualize_beam_f3()` gained `off_screen`, `output_dir` and `screenshot_name`
  parameters; with `beam_f3_off_screen=True` (the default) it writes a PNG.
- `calculate_beam_f3()` combined with `calculate_vertex_Real=False` now raises a
  clear `ValueError` rather than silently recomputing Vertex_Real internally.
  Beam_F3 is defined relative to Vertex_Real, so the combination was never valid.

### Performance

These changes do not alter any computed coordinate; they remove redundant work.

- `calculate_beam_f3_coordinates()`, `find_ref_beam_f3()`,
  `find_ref_point_on_nz_vertexreal()` and `determine_electrodes_geo()` now accept
  optional `geoalg`, `Cz_AP` and `vertex_Real` arguments, and `main()` passes the
  values it has already computed. Previously each of these functions recomputed
  them from scratch. Per subject this reduces `find_Cz_AP()` from five
  evaluations to one and `find_vertex_Real()` from six to two, eliminating
  roughly 36 redundant exact-geodesic queries.
- `PyGeodesicAlgorithmExact` is now constructed once per subject rather than four
  times.
- `validate_faces()` is vectorised instead of looping over triangles in Python
  (~80x faster on an undecimated scalp mesh). Output is identical, verified
  against the previous implementation on 500 randomised cases including
  degenerate triangles.

## [0.1.1] — 2026-06

State of the code released alongside the preprint. Functionally identical to
0.1.0 plus documentation revisions. **Contains the `beam_f3_coordinates.csv`
defect described under 0.2.0.**

## [0.1.0] — 2026-06

Initial release.
