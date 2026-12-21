## Assessment

**The main pulmonary artery is enlarged. Pulmonary hypertension is possible**, although the CT measurements alone cannot establish the diagnosis.

### Measurements

| Measurement | Axial slice | Result |
|---|---:|---:|
| Main pulmonary artery at bifurcation | 298 | 32.7 mm |
| Ascending aorta | 298 | 35.9 mm |
| Main pulmonary artery 6 mm lower | 290 | 35.3 mm |
| Pulmonary artery / aorta ratio | 298 | 0.91 |

[View annotated measurements and lung windows](./pulmonary_artery_measurements.png)

**Method.** Voxel spacing is 0.8164 × 0.8164 × 0.75 mm. Slices are numbered from zero inferiorly. I measured outer-wall to outer-wall diameters on axial mediastinal windows, perpendicular to the pulmonary trunk's long axis, checking adjacent slices and multiplanar views. Estimated measurement uncertainty is approximately ±1–2 mm.

### Criteria and interpretation

- **Absolute-size criterion — met.** Both measurements exceed the commonly used 29–30 mm threshold and the Framingham upper reference values of 29 mm for men and 27 mm for women.
- **Ratio criterion — not met.** The ratio of 32.7/35.9 = 0.91 falls below the conventional pulmonary hypertension threshold of 1.0. It is borderline relative to the Framingham upper reference of 0.9.

The relatively large ascending aorta lowers the ratio despite absolute pulmonary artery enlargement. This discrepancy reduces the specificity of the finding for pulmonary hypertension.

### Possible explanation and next step

There are extensive bilateral patchy ground-glass and consolidative opacities, particularly evident on slices 228 and 328. These suggest multifocal inflammatory or infectious lung disease. Associated hypoxic pulmonary vasoconstriction could transiently elevate pulmonary arterial pressure and contribute to the enlargement.

**Next test — transthoracic Doppler echocardiography** to assess pulmonary pressure probability, right ventricular size and function, and potential left-heart contributors. Right-heart catheterization is the definitive confirmatory test when clinically indicated.

The main limitations are the apparently unenhanced acquisition, indistinct adjoining vascular walls, cardiac motion, and absence of clinical or hemodynamic information. Chronic pulmonary hypertension cannot be confirmed or excluded from this CT alone.

```json
{
  "slice": 298,
  "pulmonary_artery_mm": 32.7,
  "pulmonary_artery_8_slices_lower_mm": 35.3,
  "aorta_mm": 35.9,
  "ratio": 0.91,
  "size_criterion_met": "yes",
  "ratio_criterion_met": "no",
  "pulmonary_hypertension": "possible"
}
```
