# Filament oscillation monitoring: measurement pipeline and data

Code and data of

> Tan S., Warmuth A., Shen Y., Schuller F., Fang Y., Zhou X. (2026), *From snapshots to monitoring: jet after jet
> turns filament oscillations into a repeatable seismological probe*, Monthly Notices of the Royal Astronomical
> Society: Letters, accepted. DOI: to be added.

Between 2011 November 23 and 29, ten coronal jets entered one quiescent filament north of active region
NOAA 11360, and each of them triggered a large-amplitude longitudinal oscillation (LALO). This repository contains

* the **measurement pipeline** used for the ten oscillations in GONG Hα images: filament spine, rotating slits,
  manual point selection, the fit to the selected points, the **automatic fit** to the time–space diagram and
  the thread-width test (Section 2 and Appendix B of the Letter);
* the **measured data** of all ten oscillations: spine points, slits, time–space diagrams of the selected slits,
  selected points, dark-band tracks, and the adopted values of Table 1;
* a script that **reproduces Table 1** (and Supplementary Table S1) from these data.

The earlier papers on the same filament and the jet of 2011 November 29 are
[Tan et al. 2022, MNRAS 516, L12](https://doi.org/10.1093/mnrasl/slac069) (Paper I) and
[Tan et al. 2023, MNRAS 520, 3080](https://doi.org/10.1093/mnras/stad295) (Paper II).

---

## Contents

```
lalo/                       the pipeline as a Python package
  constants.py              pixel scale, slit settings, seismology constants
  io.py                     reading GONG sub-frames and their times; event-file format
  preprocess.py             bad frames, frame normalisation, resampling onto a 1-min grid
  geometry.py               spine spline, rotating slits, slit intensities
  pickers.py                the two interactive tools (spine points, selected points)
  model.py                  damped sinusoid with linear drift; turning points
  fitting.py                fit to the selected points, automatic fit, dark-band tracks
  seismology.py             dip radius of curvature R and minimum field strength B_min
  table.py                  adopted values and uncertainties of Table 1
scripts/
  step0_prepare_subframes.py   (helper) GONG sub-frames aligned for the solar rotation
  step1_pick_spine.py          step 1: click the filament spine
  step2_rotating_slits.py      steps 2-4: measuring position, 25 rotating slits, angle overview
  step3_pick_points.py         step 5: click the oscillating thread -> event file
  step4_fit_event.py           steps 6-8: fits, adopted values, seismology of one event
  reproduce_table1.py          Table 1 (and Table S1) of the Letter from data/
examples/
  look_at_event.py          the data of one event, without fitting
data/
  events/event_01.npz ... event_10.npz    time-space diagrams, points, spine, slits, tracks of each event
  table1.csv                adopted values (Table 1 of the Letter)
  spine_points.csv          the fitted spine of each event (100 points)
  selected_points.csv       the manually selected points of each event
  slits.csv                 the 25 rotating slits of each event, and the selected one
  dark_band_tracks.csv      half-depth edges and centre of the dark band, per minute
  dark_band_fits.csv        fits to these tracks (Supplementary Table S1)
  jets.csv, jet_fronts.csv  speeds and arrival times of the ten jets (Appendix A)
```

## Installation

```bash
git clone https://github.com/<github-user>/filament-oscillation-monitoring.git
cd filament-oscillation-monitoring
python -m pip install -r requirements.txt
```

Python 3.9 or later with numpy, scipy, pandas, matplotlib and astropy. sunpy and reproject are needed only for
`step0_prepare_subframes.py`. The interactive steps (1 and 5) need a matplotlib window, so run them from a
terminal, not inside Jupyter. Tested with Python 3.13, numpy 2.5, scipy 1.18, pandas 3.0, matplotlib 3.11 and
astropy 8.0.

## Quick start

Reproduce Table 1 of the Letter from the released data (about 2 min; the automatic fit takes most of it):

```bash
python scripts/reproduce_table1.py            # add --tracks for Supplementary Table S1
```

It fits every event again, writes `results/table1_reproduced.csv` and compares it with `data/table1.csv`:

```
     t0_utc               alpha_deg  A_Mm  A_err_Mm  V_kms  P_min  P_err_min  tau_min   R_Mm  Bmin_G adopted_fit  P_h
n
1   2011-11-23 11:50:24      22.50  25.24      3.28  39.27  67.31       0.81   175.89  135.20   20.72   automatic  1.12
...
8   2011-11-27 23:00:14      26.25  29.75      3.38  37.18  83.79       1.71   120.54  234.51   27.28   automatic  1.40
...
largest absolute difference from data/table1.csv: 5.19e-07 (tau_min); t0 and adopted fit identical
```

Look at one event, or fit it on its own:

```bash
python examples/look_at_event.py 8                               # results/event_08_overview.png
python scripts/step4_fit_event.py data/events/event_08.npz --tracks
```

## The measurement procedure

The oscillations were measured with a semi-automatic pipeline. Every step can be rerun on its own, and the same
input gives the same result. The steps involving human judgement (1, 2, 4, 5) are recorded in `data/`, so that
everything after them can be repeated exactly.

| Appendix B | What is done | Code |
|---|---|---|
| data preparation | GONG Hα sub-frames around the filament, aligned for the differential rotation | `step0_prepare_subframes.py` (helper) |
| 1. Spine | 5 points clicked along the filament; cubic parametric spline, sampled at 100 points | `step1_pick_spine.py`, `geometry.spine_from_points` |
| 2. Measuring position | candidate slit centres every 5 spine points; the one with the clearest oscillation is adopted | `step2_rotating_slits.py --scan` |
| 3. Rotating slits | slit of 150 px (100 px + 50 px about the spine point) and 3 px width, rotated through 25 angles, 0–90° in 3.75° steps | `step2_rotating_slits.py --pivot`, `geometry.rotating_slits` |
| (preparation of the diagrams) | bad frames bridged, frames normalised, resampled onto a 1-min grid | `preprocess` |
| 4. Angle selection | the 25 diagrams inspected together; α = angle with the clearest oscillation | `slits_grid.png` |
| 5. Point selection | 40 guide lines equally spaced in time; one point on the oscillating thread per line | `step3_pick_points.py`, `pickers.PointPicker` |
| 6. Fit to the points | equation (1), t0 at the first turning point, bootstrap errors | `fitting.fit_points` |
| 7. Automatic fit | the curve along which the moving material is darkest, by differential evolution | `fitting.fit_auto` |
| 8. Thread-width test | half-depth edges and centre of the dark band, each fitted with equation (1) | `fitting.dark_band_tracks`, `fitting.fit_tracks` |
| Table 1 | adopted values and uncertainties | `table.adopted_values` |
| Seismology | R and B_min from the pendulum model with the solar curvature | `seismology` |

### Model (equation 1)

```
s(t) = A sin[2π (t − t0)/P + φ] exp[−(t − t0)/τ] + b (t − t0) + s0 ,      V = 2π A / P
```

`t` in minutes since the first frame, `s` in pixels along the slit. In the code the parameters are
`p = [s0, b, A, P, g, φ]` with `g = 1/τ`; `t0` is a fixed reference time, not a free parameter.

### Diagrams (between steps 3 and 4)

* Frames that decorrelate from both neighbours are replaced by linear interpolation between the nearest good
  frames (a change of GONG site breaks the correlation on one side only and is kept).
* Every frame is divided by its median over all 25 slits, which removes intensity jumps between GONG sites.
* The frames are resampled onto a uniform 1-min grid using the observing times in the FITS headers
  (DATE-OBS). `real` marks the grid minutes with a frame within ±0.6 min; the others are interpolated and are
  ignored by the automatic fit.

### Fit to the selected points (step 6)

1. A preliminary fit referred to the first point: grid in P (30–120 min, 1-min steps) and 1/τ
   (0, 0.004, 0.008, 0.015, 0.03 min⁻¹) with the linear parameters solved by least squares, then a non-linear
   least-squares refinement.
2. `t0` = the first turning point of this curve later than P/8 before the first selected point, so that `A`
   is the displacement at the first maximum excursion of the regular oscillation.
3. Equation (1) is fitted again with `t0` fixed. Errors: the larger of the covariance errors and the standard
   deviations of 1000 fits to residual-bootstrap samples (fixed seed).

### Automatic fit (step 7)

The automatic fit uses the whole time–space diagram instead of the individual points:

1. **Darkness map.** `D = −G[I − median_t(I)] / (1.4826 MAD)`: each position minus its temporal median, smoothed
   with a Gaussian of σ = (1.5 min, 1.0 px) and divided by the robust standard deviation. Static dark
   structures disappear and the moving filament material stands out (positive D = darker than usual). D is then
   divided by its standard deviation, set to zero in minutes without a frame and smoothed with σ = (1.0 min, 0.8 px).
2. **Score.** For a trial curve s(t) of equation (1), D is sampled (bilinear interpolation) at five offsets across
   ±h px of the curve at every minute between the first and the last selected point; the score is the mean.
3. **Search.** Differential evolution (population 25, at most 300 generations, tolerance 1e-7, final polishing)
   with `t0` kept from the fit to the points p and the other parameters in a box around p:

   | parameter | range |
   |---|---|
   | s0 | p ± 12 px |
   | b | p ± 0.06 px min⁻¹ |
   | A | 0.4–1.8 × A of p |
   | P | ±20 % of P of p |
   | 1/τ | 0–0.05 min⁻¹ |
   | φ | p ± π/3 |

   The search runs six times (random seeds 0, 1, 2 × half-widths h = 1 and 2 px) and the best score is kept.
4. **Acceptance.** The solution is accepted only if A and P are not on the boundary of the box (within 0.1 % of
   its width), a damping is found (1/τ > 10⁻⁵ min⁻¹), and P changes by less than 2 min between the six runs.

For eight of the ten events the solution is accepted. For oscillations 5 and 7, where several threads overlap, it
is not, and Table 1 lists the fit to the points instead.

### Adopted values and uncertainties (Table 1)

* Adopted value: the automatic fit where it is accepted, otherwise the fit to the selected points.
* Uncertainty: the largest statistical error of the accepted fits combined in quadrature with half the
  difference between the two fits. Where only one fit is accepted, the median relative half-difference of the
  other events is used instead.
* V = 2πA/P; τ/P with propagated errors; R and B_min from P with errors propagated from σ_P only.

### Thread-width test (step 8)

In every minute between the first and the last selected point, on the diagram smoothed with σ = 1 (min, px):
the darkest pixel within ±12 px of the fit to the points is located; the local bright level is the 85th
percentile within ±30 px of it, and the depth is the difference. Walking outwards from the darkest pixel, the two
edges are where the intensity rises above the darkest value plus half the depth (linear interpolation between
pixels), and the centre is the darkness-weighted mean position between the two edges. Minutes without a frame,
bands that run off the slit and bands wider than 60 px are skipped. Each of the three tracks is fitted with
equation (1) (t0 fixed, soft-L1 loss with a scale of 2 px; errors: the larger of the covariance errors and the
scatter of 200 bootstrap fits). A track is counted as usable if its period is within 30 % of the adopted one
and 20 < τ < 1000 min.

### Seismology (equation 2)

Pendulum model with the solar curvature (Luna et al. 2022, A&A 660, A54):

```
x = P / P_sun,  P_sun = 2π sqrt(R_sun / g0) = 2.78 h,  R_sun = 696 Mm,  g0 = 274 m s⁻²
R = R_sun x² / (1 − x²)
B_min = sqrt(μ0 ρ g0 R) = (47 ± 24) sqrt(R / R_sun) G   for ρ = 2×10⁻¹¹ … 2×10⁻¹⁰ kg m⁻³
```

The density range is a systematic factor (±51 %) common to all events and is not included in the errors.

## Running the pipeline on your own data

```bash
# 0. sub-frames of the event, aligned for the solar rotation (helper; needs sunpy and reproject)
python scripts/step0_prepare_subframes.py GONG_DIR my_event/sub --start 2011-11-23T10:00 \
       --end 2011-11-23T16:00 --bottom-left -725 225 --top-right -525 625

# 1. click 5 points along the filament                  -> my_event/spine.npz
python scripts/step1_pick_spine.py my_event/sub --out my_event/spine.npz

# 2. look for the measuring position (one slit every 5 spine points) -> my_event/pivot_scan.png
python scripts/step2_rotating_slits.py my_event/spine.npz --scan --out my_event/slits.npz
#    the 25 rotating slits at the adopted spine point   -> my_event/slits.npz, my_event/slits_grid.png
python scripts/step2_rotating_slits.py my_event/spine.npz --pivot 65 --out my_event/slits.npz

# 3. choose the slit with the clearest oscillation in slits_grid.png and click the thread -> event file
python scripts/step3_pick_points.py my_event/slits.npz --slit 6 --out my_event/event.npz

# 4. fits, adopted values and seismology                 -> results/event_fit.csv, results/event_fit.png
python scripts/step4_fit_event.py my_event/event.npz --tracks
```

* Input of step 1: a folder with one FITS file per frame (sorted by file name) and the observing time in
  DATE-OBS. The Letter used GONG Hα images (https://gong.nso.edu) at 1-min cadence.
* The pixel scale is 0.773 Mm per pixel for the GONG images of the Letter; use `--scale` in step 4 for other data.
* Start the selected points when the filament has recovered a clear structure after the jet; the fit begins at
  the first point.
* The event file written by step 3 has the format of `data/events/event_NN.npz`, so every function and script
  that works on the released events works on your own.

## Data

### `data/events/event_NN.npz` (one per oscillation, NN = 01–10)

| key | content |
|---|---|
| `diagram` | time–space diagram of the selected slit, shape (n_time, n_pix), float32: intensity divided by the median of each frame over the 25 slits, on the 1-min grid |
| `real` | bool (n_time): a GONG frame lies within ±0.6 min of the grid minute |
| `time_min` | grid times, minutes since the first frame |
| `first_frame_utc` | UT of the first frame |
| `points_t_min`, `points_k_px` | the manually selected points: time [min] and pixel index along the slit |
| `slit_length_px` | length L of the selected slit in samples |
| `spine_xy_px` | the fitted spine, 100 points (x, y) [px] |
| `pivot_index` | spine point on which the slits are centred |
| `slit_ends_xy_px` | (25, 2, 2): start and end point (x, y) of each slit |
| `slit_angles_deg` | angle of each slit from the local spine tangent |
| `slit_selected` | index of the selected slit; α = `slit_angles_deg[slit_selected]` |
| `frame0` | first GONG sub-frame (for display) |
| `frame0_crpix`, `arcsec_per_px` | reference pixel (disc centre) and plate scale of the sub-frame |
| `tracks` | dark-band tracks, columns: t [min], lower edge, centre, upper edge, darkest pixel [px], depth |
| `ref_t0_min`, `ref_points_fit`, `ref_points_fit_err` | t0 and the fit to the points (p and errors), as in the Letter |
| `ref_auto_fit`, `ref_auto_accepted` | the automatic fit and whether it was accepted, as in the Letter |

Read an event with `lalo.io.load_event(path)` or `numpy.load(path)`.

### CSV files

| file | columns |
|---|---|
| `table1.csv` | `n`; `jet_utc` (jet front at the measuring position), `v_jet_kms`, `v_jet_err_kms`; `t0_utc`; `alpha_deg`; `A_Mm`, `V_kms`, `P_min`, `tau_min`, `tau_over_P`, `R_Mm`, `Bmin_G` with their `_err_` columns; `adopted_fit` (`automatic` or `points`) |
| `spine_points.csv` | `n`, `i` (0–99), `x_px`, `y_px`, `solar_x_arcsec`, `solar_y_arcsec` (at the time of the first frame), `is_pivot` |
| `selected_points.csv` | `n`, `i`, `t_min`, `utc`, `k_px`, `s_Mm` (the along-slit distance of the Letter's figures) |
| `slits.csv` | `n`, `slit` (0–24), `angle_deg`, `selected`, end points in px and arcsec |
| `dark_band_tracks.csv` | `n`, `t_min`, `lower_k`, `centre_k`, `upper_k`, `darkest_k` [px], `depth` |
| `dark_band_fits.csv` | `n`, `track` (paper naming), `P_min`, `tau_min`, `A_Mm` with errors, `usable` |
| `jets.csv` | `n`, `jet_utc`, `v_jet_kms`, `v_jet_err_kms`, `method`, jet base and measuring position (Carrington lon/lat), `base_to_pivot_Mm` |
| `jet_fronts.csv` | `n`, `kind` (`click`: every mark; `used`: one per distance), `t_minus_t0_min`, `s_Mm` (distance from the jet base), `utc` |

The jets (Appendix A) were measured by hand on AIA 304 Å time–distance diagrams along a straight slice from the
jet base through the measuring position: the front was marked every 10 Mm and a straight line through these
arrival times gives the speed and the time at which the front reached the measuring position.

## Conventions

* **Time.** Minutes since the first frame of each event. Frame times are those of the FITS headers, interpolated
  onto a uniform 1-min grid.
* **Pixel scale.** 0.773 Mm per pixel: the GONG images are remapped to a solar radius of 900 px
  (695.7 Mm / 900 px).
* **Image coordinates.** The frames are read with the row axis flipped (as in the original pipeline), so
  (x, y) = (column, row) of an image shown with `imshow(origin='upper')`, north up. In the original FITS
  sub-frame the row is `ny − 1 − y`, and the helioprojective coordinates are
  `Solar-X = (x + 1 − CRPIX1) × CDELT`, `Solar-Y = (ny − y − CRPIX2) × CDELT` (given in `spine_points.csv` and
  `slits.csv`).
* **Slit coordinate.** `k` is the sample index along the slit from its start point (`slit_ends_xy_px[sel][0]`,
  on the 100 px side) to its end point. The figures of the Letter use `s = (L − 1 − k) × 0.773 Mm`, with
  `L = slit_length_px`; `selected_points.csv` gives both. Because `s` runs opposite to `k`, the "lower" edge in
  `k` is the "upper boundary" in the Letter (`dark_band_fits.csv` uses the Letter's naming).
* **Angles.** Clockwise from the local spine tangent as seen with north up, 0–90° in 3.75° steps; the angle of
  the selected slit is uncertain by at least ±1.9°.

## Reproducibility

* `scripts/reproduce_table1.py` reproduces `data/table1.csv` to better than 10⁻⁶ (the precision of the CSV file),
  and with `--tracks` the dark-band fits of Supplementary Table S1.
* All random numbers (bootstrap, differential evolution) use fixed seeds. Another SciPy version can make the
  differential-evolution search take a different path, which may change the automatic fit in the last digits.
* The interactive steps are recorded in `data/`. In the work for the Letter the points were clicked on the
  diagrams in frame units and converted to minutes with the frame times; the released `points_t_min` are these
  converted values. The fitting functions are those used for the Letter, renamed and documented; they reproduce
  Table 1 exactly.

## Citation

If you use this code or these data, please cite the Letter (see also `CITATION.cff`):

```bibtex
@article{Tan2026filamentmonitoring,
  author  = {Tan, Song and Warmuth, Alexander and Shen, Yuandeng and Schuller, Fr{\'e}d{\'e}ric and Fang, Yue and Zhou, Xinping},
  title   = {From snapshots to monitoring: jet after jet turns filament oscillations into a repeatable seismological probe},
  journal = {Monthly Notices of the Royal Astronomical Society: Letters},
  year    = {2026},
  note    = {accepted}
}
```

## Licence and acknowledgements

The code is released under the MIT licence (`LICENSE`). The GONG Hα data are provided by the National Solar
Observatory (https://gong.nso.edu) and the SDO/AIA data by the Joint Science Operations Center
(http://jsoc.stanford.edu); the cut-outs in `data/events/` are derived from GONG data.

Contact: Song Tan, song.tan@uni-potsdam.de

## 中文简介

本仓库公开 Tan et al.（2026, MNRAS Letters）的测量流程和数据：2011 年 11 月 23–29 日，同一条宁静区暗条被十股喷流
依次触发大振幅纵向振荡。流程包括暗条脊线拾取、25 个角度的旋转切片、手动选点、对选点的阻尼正弦拟合、对时空图的
自动拟合（暗度图 + 差分进化，带接受判据）以及暗带边界检验；数据包括十次振荡的脊线点、切片、所选切片的时空图、
手动选点和暗带轨迹。运行 `python scripts/reproduce_table1.py` 即可由公开数据重现论文表 1。
