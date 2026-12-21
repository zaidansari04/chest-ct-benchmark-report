## Quantitative lung assessment

**Both lungs are abnormal.** There are extensive bilateral ground-glass opacities with patchy denser consolidation, particularly in the posterior and lower lungs. The apices are relatively spared.

### Measurements

| Measurement | Right lung | Left lung | Both lungs |
|---|---:|---:|---:|
| Volume | 2.04 L | 1.64 L | **3.68 L** |
| Mean density | −607 HU | −588 HU | **−599 HU** |
| Below −750 HU | 35.1% | 30.4% | **33.0%** |
| −750 to <−300 HU | 50.8% | 54.8% | **52.6%** |
| −300 HU or above | 14.1% | 14.8% | **14.4%** |

Approximately **67% of the segmented lung volume** falls within the ground-glass or dense attenuation ranges. This includes normal vessels and other structures, so it overestimates the actual percentage of diseased tissue.

### Segmentation and method

- **Scan geometry** — 1024 × 1024 × 237 voxels, with spacing of 0.4082 × 0.4082 × 1.5 mm. Each voxel occupies 0.249945 mm³.
- **Axial extent** — Patient's right lung on slices 54–220 and left lung on slices 69–219, numbered from zero inferiorly.
- **Representative abnormal slices** — 81, 96, 113, 129, 145, 161 and 180. Slice 204 shows relative apical sparing.
- **Method** — Adaptive attenuation thresholding, 3D connected-component segmentation, central airway exclusion, physical-space morphological closing and hole filling to retain consolidation, hazy lung and intrapulmonary vessels. I reviewed the contours in axial, coronal and sagittal planes. All reported density measurements use the original, unsmoothed CT values.

Download segmentation mask · [View contour overlays](./lung-segmentation-contours.png) · Reproduction script

The mask uses label 1 for the patient's right lung and label 2 for the left.

### Reconstruction effect and normal comparison

The sharp 1024-matrix reconstruction increases voxel-level noise and broadens the attenuation distribution. Voxels cross both HU thresholds, affecting the measured percentages.

I tested this by applying Gaussian smoothing (0.82 mm in-plane standard deviation) within the unchanged lung mask.

| Attenuation band | Original | Smoothed |
|---|---:|---:|
| Normally aerated | 33.0% | 29.8% |
| Ground-glass range | 52.6% | 58.5% |
| Dense | 14.4% | 11.7% |

The mean density changed by less than 1 HU. The sharp reconstruction therefore materially affects the band percentages while leaving the overall mean relatively stable.

A healthy, well-inspired adult lung typically has a mean attenuation around **−800 to −900 HU**, with most voxels below −750 HU and a small dense fraction attributable mainly to vessels. These are approximate reference values that depend on inspiration and reconstruction technique.

### Uncertainty and next step

Alternative segmentation settings yielded 3.59–3.72 L total volume, mean density between −610 and −594 HU, and a dense fraction of 13.0–15.0%. These are sensitivity estimates. Additional limitations include respiratory motion, partial-volume effects, uncertain hilar boundaries and unknown inspiratory effort.

The bilateral abnormalities warrant radiologist review and clinical correlation, including oxygenation assessment. For longitudinal quantification, a matched, smoother reconstruction would improve comparability.

```json
{
  "total_volume_l": 3.68,
  "right_volume_l": 2.04,
  "left_volume_l": 1.64,
  "mean_lung_hu": -599,
  "percent_below_minus750": 33.0,
  "percent_minus750_to_minus300": 52.6,
  "percent_minus300_or_above": 14.4,
  "both_lungs_abnormal": "yes"
}
```
