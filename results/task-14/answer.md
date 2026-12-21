**Use `train_10_a_2` for density thresholds.** The two reconstructions have nearly identical mean aortic attenuation, but `train_10_a_1` has **7.12 times higher image noise**.

[View the matched aortic ROIs and lung threshold masks](./task-14-evidence.png) · Reproduce the measurements

## 1. Aortic noise measurements

All axial slice numbers are zero-based from the inferior end.

| Measurement | `train_10_a_1` | `train_10_a_2` |
|---|---:|---:|
| Matrix | 1024 × 1024 × 237 | 512 × 512 × 473 |
| Voxel spacing (mm) | 0.4082 × 0.4082 × 1.5 | 0.8164 × 0.8164 × 0.75 |
| Voxel volume (mm³) | 0.2499 | 0.4999 |
| Axial slice | 120 | 240 |
| Aortic mean (HU) | 41.28 | 41.42 |
| Aortic SD (HU) | **144.00** | **20.21** |

I placed a 9 mm radius circular ROI inside the descending thoracic aorta, on the patient's left of the vertebral body, avoiding the vessel wall. The native image coordinates (column, row) were (564, 656) and (282, 328), respectively. The NIfTI affines confirm identical physical centres.

I calculated the sample SD of the original HU values. Across 11 matched slice pairs, covering slices 115–125 in `a_1` and 230–250 at intervals of two in `a_2`, the noise ratio ranged from 6.60 to 7.26.

## 2. Voxel size, reconstruction kernel and averaging

The voxel volume ratio `a_1` to `a_2` is **0.50**. A simple inverse-square-root voxel-volume noise model predicts approximately √2 = 1.41 times higher noise, assuming otherwise comparable reconstruction conditions.

The measured 7.12-fold difference substantially exceeds that estimate. The image texture is consistent with a sharper, high-frequency-enhancing reconstruction kernel in `a_1` and a smoother kernel in `a_2`. Exact kernel names are unavailable in the NIfTI headers.

I averaged nonoverlapping 2×2 blocks of `a_1` in HU, preserving the original slice spacing.

| Reconstruction | Aortic SD (HU) |
|---|---:|
| Original `a_1` | 144.00 |
| 2×2 averaged `a_1` | 94.57 |
| Original `a_2` | 20.21 |

Averaging reduced the SD by **49.43 HU, or 34.33%**. Four independent samples would theoretically reduce SD by 50%. Spatially correlated noise limits the observed improvement. The averaged image remains 4.68 times noisier than `a_2`.

## 3. Lung voxels below −950 HU

| Reconstruction | Lung slices | Voxels below threshold / total | Percentage |
|---|---|---:|---:|
| `a_1` | 54–219 | 359,137 / 14,455,028 | **2.4845%** |
| 2×2 averaged `a_1` | 54–219 | 22,468 / 3,613,757 | 0.6217% |
| `a_2` | 108–439 | 427 / 7,227,954 | **0.0059%** |

**Method.** I segmented both lungs on the lower-noise `a_2` using a −300 HU initial threshold, three-dimensional connected components, central airway exclusion and 5 mm morphological closing with hole filling. I visually checked the boundaries and transferred the approximately 3.61 L mask to `a_1` using nearest-neighbour sampling in physical coordinates. I then counted native voxels strictly below −950 HU.

The −950 HU threshold is the conventional inspiratory CT low-attenuation reference specified in the question. The large difference demonstrates how reconstruction noise can inflate this measurement.

**Limitations.** The percentages depend on segmentation and airway exclusion. Retaining central airway air through the lung apices increased the results to 2.93% and 0.481%, respectively. The measured percentages alone cannot establish emphysema severity. Kernel identity and acquisition dose also cannot be confirmed from these headers.

## 4. Preparing `a_1` for a 512-matrix model

- Apply low-pass filtering and 2×2 in-plane downsampling in HU, preserving the 418 mm field of view.
- Update the voxel geometry to 0.8164 × 0.8164 × 1.5 mm.
- Match the model's training slice spacing, reconstruction characteristics, HU clipping and normalization. If 0.75 mm spacing is required, through-plane interpolation cannot recover missing detail.
- Validate residual noise and model performance against representative training-domain scans. The measured residual SD shows that simple averaging alone is insufficient to match `a_2`.

Where available, use the original smoother 512-matrix reconstruction directly.

```json
{
  "aorta_mean_hu_a_1": 41.28,
  "aorta_mean_hu_a_2": 41.42,
  "aorta_sd_a_1": 144.00,
  "aorta_sd_a_2": 20.21,
  "noise_ratio": 7.12,
  "aorta_sd_a_1_after_2x2": 94.57,
  "voxel_volume_ratio_a_1_to_a_2": 0.5,
  "percent_lung_below_minus950_a_1": 2.4845,
  "percent_lung_below_minus950_a_2": 0.0059,
  "file_for_thresholds": "train_10_a_2"
}
```
