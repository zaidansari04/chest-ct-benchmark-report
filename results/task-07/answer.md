**Patient 1 has no convincing CT evidence of emphysema.** The more reliable reconstruction for lung densitometry is `train_1_a_1.nii.gz`.

### Measurements

Both reconstructions were measured using exactly the same lung mask.

| Measurement | `train_1_a_2.nii.gz` | `train_1_a_1.nii.gz` |
|---|---:|---:|
| Emphysema index (< −950 HU) | **7.66%** | **0.24%** |
| Mean lung density | −784.34 HU | −777.29 HU |
| 15th-percentile density | −915 HU | −872 HU |
| Voxels below −950 HU | 349,394 | 11,021 |

### Method and slice coverage

- **Image dimensions:** 512 × 512 × 303 voxels.
- **Voxel spacing:** 0.820906 × 0.820906 × 1.000 mm.
- **Patient's right lung:** axial slices 21–269 inclusive.
- **Patient's left lung:** axial slices 35–258 inclusive.
- **Combined mask:** 4,560,664 voxels, approximately 3.073 L.

I segmented both lungs on `a_1` using a −400 HU threshold, three-dimensional connected components, central airway exclusion and slice-wise hole filling. The two files have identical spatial geometry, allowing direct application of the mask without resampling.

I calculated the index as 100 times the number of masked voxels strictly below −950 HU divided by the total masked voxel count. Density statistics used the original HU values.

### Why the results differ

`a_2` appears to use a sharper, noisier reconstruction. In an identical central tracheal air sample on slices 208–212, the measured noise standard deviation was **62.9 HU in `a_2` versus 18.9 HU in `a_1`**.

This broadens the attenuation distribution and artificially increases the number of very low-density voxels. Only 2.34% of the below-threshold voxels in `a_2` were also below threshold in `a_1`.

Visual inspection, including slices 82, 170 and 210, shows predominantly scattered low-density pixels without convincing emphysematous destruction or bullae. There are airway-related abnormalities at the right lung base, particularly around slices 60–110.

### Interpretation and limitations

The conventional inspiratory CT emphysema metric uses −950 HU, with approximately 5% low-attenuation volume commonly used as a research threshold. Its interpretation depends on reconstruction technique and inspiratory effort.

The smoother reconstruction's 0.24% index and visual appearance argue against appreciable emphysema. Omitting mask hole filling changed the indices to 7.87% and 0.25%, respectively, and changed mean densities by approximately 16–18 HU. Exact reconstruction kernels and inspiratory effort cannot be confirmed from these NIfTI headers.

**Next step:** No repeat CT is indicated solely for this discrepancy. If COPD is clinically suspected, correlate with spirometry and formal radiology review.

[Comparison images](./task-07-evidence.png) · Lung mask · Reproducible calculation

```json
{
  "percent_below_minus950_a_2": 7.66,
  "percent_below_minus950_a_1": 0.24,
  "mean_lung_hu_a_2": -784.34,
  "mean_lung_hu_a_1": -777.29,
  "percentile15_hu_a_2": -915,
  "percentile15_hu_a_1": -872,
  "reliable_file": "train_1_a_1",
  "emphysema": "no"
}
```
