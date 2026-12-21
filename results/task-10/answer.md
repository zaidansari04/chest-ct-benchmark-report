## Intensity audit

**The volume needs preprocessing before training.** It contains a nonphysical padding code, a substantial below-air intensity tail and 82 extremely bright voxels. All 82 bright outliers are outside the patient.

The scan contains 79,429,632 voxels, with dimensions **512 × 512 × 303** and spacing **0.820906 × 0.820906 × 1.000 mm**. Axial slices are numbered 0–302, inferior to superior.

### 1. Nonphysiological intensity groups

| Group | Intensity | Voxel count | Location and interpretation |
|---|---:|---:|---|
| Padding | −8192 | 5,371,281 (6.7623%) | All four corners on every slice, 0–302. Outside the circular reconstruction field. |
| Below-air tail | −3111 to −1025 HU | 9,512,464 (12.8446% of nonpadding) | All slices. Predominantly external air, with smaller contributions from lung, airway and gastrointestinal gas. Consistent with reconstruction noise and undershoot. |
| Bright inferior outliers | 3202–12068 HU | 50 | Slices 2–7, posterior to the patient, near the midline on the CT table. |
| Bright superior outliers | 3100–7295 HU | 32 | Slices 262–265, 270–271, 275–291 and 298–302, at the patient's left posterior table edge. |

The bright groups are consistent with external table hardware and associated reconstruction artifacts. **None are inside the patient.**

Approximately 99.06% of the below-air tail lies outside the estimated body contour. The most negative nonpadding value, −3111 HU, occurs on slice 5 immediately beside the brightest table artifact. All 23 nonpadding voxels below −2000 HU occur around this artifact on slices 3–6.

Ordinary external air and support structures also contribute approximately 27.6 million voxels within the conventional HU range. Intensity clipping alone will leave these in the image.

### 2. Circular scan field

**Estimated diameter ≈ 500 mm.**

The padding mask contains exactly 17,727 pixels per slice. I fitted a circle by least squares to 774 boundary transitions between padding and valid pixels. The fitted radius was 304.53 pixels.

\[
D=2(304.53)(0.820906)=499.99\text{ mm}
\]

Independent fits to different portions of the boundary gave 499.3–500.2 mm. The stored image width is 420.30 mm, so the circular field extends beyond the rectangular image.

### 3. Recommended preprocessing

1. Save a validity mask using `volume != -8192`.
2. Replace padding with −1024 HU.
3. Clip the volume to **[−1024, 3071] HU** before interpolation or normalization.
4. Exclude padding from training statistics. For anatomy-focused training, also mask or crop external air and the table while preserving internal lung air.

| Mean intensity | Before | After |
|---|---:|---:|
| Entire stored volume | −1045.7561 | −555.7633 HU |
| Nonpadding voxels only | −527.4555 HU | −521.8031 HU |

The JSON uses the entire-volume means, including the replaced padding.

### 4. Method, references and limitations

I inspected the NIfTI header, counted the complete integer histogram, localized thresholded voxels and reviewed axial images at lung and extended intensity windows. I estimated the body contour using Gaussian smoothing, a −400 HU threshold, largest-component selection and hole filling.

The reference values were air at approximately −1000 HU, water at 0 HU and the conventional 12-bit CT range of −1024 to 3071 HU. An anterior external-air sample measured −1000.3 ± 49.0 HU, supporting the assumed calibration.

The intensity counts are exact. Body-contour assignments and hardware identification are estimates. The original scanner metadata would be needed to confirm the precise artifact mechanism. The next step is to apply the preprocessing and verify the resulting histogram across the training cohort.

```json
{
  "padding_value": -8192,
  "padding_percent": 6.76231384,
  "percent_of_nonpadding_below_minus1024": 12.8445528,
  "voxels_above_3071": 82,
  "max_value": 12068,
  "min_nonpadding_value": -3111,
  "bright_outliers_inside_patient": "no",
  "scan_field_diameter_mm": 499.99,
  "mean_raw": -1045.7561,
  "mean_after_preprocessing": -555.7633,
  "clip_low": -1024,
  "clip_high": 3071
}
```
