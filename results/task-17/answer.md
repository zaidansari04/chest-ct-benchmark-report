**Coronary calcium is present.** I identified **7 separate coronary deposits**, predominantly in the left main/left anterior descending (LAD) territory, with an estimated thickness-corrected Agatston-style score of **163.3**, corresponding to a **moderate calcium burden**.

### Measurements

Axial slices are numbered from zero inferiorly, using the patient's right and left.

| Deposit | Probable vessel | Slices | Volume (mm³) | Peak (HU) |
|---|---|---:|---:|---:|
| 1 | Right coronary artery | 244–245 | 2.50 | 161 |
| 2 | Left main bifurcation | 272–276 | 13.50 | 331 |
| 3 | Proximal circumflex | 271–275 | 24.49 | 424 |
| 4 | LAD | 275–282 | 96.98 | 531 |
| 5 | LAD | 278–281 | 27.49 | 302 |
| 6 | LAD | 276–278 | 7.00 | 253 |
| 7 | Probable LAD | 272–274 | 1.50 | 200 |
| **Total** | | **244–282** | **173.46** | **531** |

[View annotated CT slices](./coronary_calcium.png) · [Measurement CSV](./coronary_calcium.csv) · Segmentation mask

### Method

- **Voxel spacing:** 0.81640625 × 0.81640625 × 0.75 mm, giving 0.499889 mm³ per voxel.
- **Detection:** Native voxels ≥130 HU, with 26-connected three-dimensional components anatomically reviewed for coronary location. The minimum volume of 1 mm³ requires three voxels at this spacing. The accepted deposits contain 347 voxels.
- **Scoring:** I summed the area of each connected focus on each axial slice, multiplied by its Agatston density factor.

| Peak attenuation (HU) | Density factor |
|---|---:|
| 130–199 | 1 |
| 200–299 | 2 |
| 300–399 | 3 |
| ≥400 | 4 |

Using the conventional 3 mm reference thickness, the correction factor is **0.75 / 3 = 0.25**. The uncorrected sum of 653.19 becomes **163.30 Agatston-style units**. The calculation is available in the reproducible measurement script.

### Uncertainty and clinical interpretation

Two additional calcified components on slices **255–262** and **257–259** follow the aortic root near the right coronary origin. I excluded them as probable aortic wall calcium. Including both would yield 9 deposits, 268.94 mm³, a peak of 642 HU and a corrected score of 263.94. The risk category remains moderate either way.

This is an opportunistic estimate from a routine chest CT. Formal Agatston scoring requires a standardized noncontrast cardiac acquisition, generally ECG-gated with approximately 3 mm reconstructions. Cardiac motion, thin-section noise, partial-volume effects and uncertain ostial attribution limit accuracy here. Thickness correction alone cannot compensate for these differences.

The result falls within the requested **moderate range of 100–399**, suggesting established calcified coronary atherosclerosis and increased cardiovascular risk. It cannot determine the degree of coronary narrowing.

**Next step:** Review cardiovascular risk factors and preventive treatment, including statin suitability, with the treating clinician. A dedicated ECG-gated calcium scan may be appropriate if a formal score would change management.

```json
{
  "coronary_calcium": "yes",
  "deposits": 7,
  "lowest_slice": 244,
  "highest_slice": 282,
  "total_volume_mm3": 173.46,
  "peak_hu": 531,
  "agatston_style_score": 163.3,
  "thickness_correction_factor": 0.25,
  "main_vessel": "left main or left anterior descending",
  "formal_score_valid": "no",
  "rough_category": "moderate (100–399)"
}
```
