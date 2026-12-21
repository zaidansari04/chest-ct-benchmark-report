## (a) Slice 170 — left subdiaphragmatic area

The rounded dark area represents **abdominal fat**. There is no evidence of a cyst.

| Measurement | Result |
|---|---:|
| Mean attenuation | −109.9 HU |
| Side to side | 99.6 mm |
| Front to back | 111.0 mm |
| Recommended action | None needed |

I measured attenuation using a central circular region of interest (ROI) of 16.3 mm radius. The density is characteristic of fat, which typically measures around −100 HU. Simple fluid measures approximately 0–20 HU and air approximately −1,000 HU.

Adjacent axial slices and coronal and sagittal reconstructions show continuity with surrounding abdominal fat, with small vessels traversing it. The dimensions are approximate because there is no discrete capsule. No further imaging, drainage or biopsy is indicated for this finding.

## (b) Slice 50 — body composition

| Measurement | Result |
|---|---:|
| Body cross-sectional area | 777.4 cm² |
| Total fat area | 384.8 cm² |
| Fat fraction | 0.495 (49.5%) |
| Mean subcutaneous fat attenuation | −101.5 HU |
| Mean paraspinal muscle attenuation | +45.6 HU |

### Method

- **Voxel spacing** was 0.81640625 × 0.81640625 × 0.75 mm. Both slices use zero-based numbering from the inferior end.
- **Body area** was calculated from the largest connected region above −300 HU, filling internal holes and excluding the scanner table. The resulting mask contained 116,639 pixels.
- **Fat area** was calculated from the 57,737 pixels within that mask measuring −190 to −30 HU inclusive. Each pixel represents 0.0066652 cm².
- **Fat fraction** was calculated by dividing fat area by body area.
- **Tissue attenuation** was measured using four subcutaneous fat ROIs and two bilateral paraspinal muscle ROIs, avoiding obvious tissue boundaries. The muscle measurement is consistent with the usual approximately +30 to +60 HU range.

### Why a threshold cannot separate fat compartments

Subcutaneous and visceral fat have overlapping HU distributions. Their distinction depends on their anatomical location relative to the abdominal muscular wall and fascia. Reliable separation requires tracing those boundaries manually or using validated anatomical segmentation.

**Limitations.** Image noise, partial-volume effects and ROI placement introduce uncertainty. Varying the body threshold from −400 to −250 HU produced body areas of 774.5–780.7 cm² and fat fractions of 49.3–49.7%. These measurements describe one axial cross-section and cannot establish whole-body fat percentage.

[View annotated measurements and segmentation](./task-19-evidence.png) · Reproducible measurement script

```json
{
  "material": "fat",
  "is_cyst": "no",
  "mean_hu": -109.9,
  "side_to_side_mm": 99.6,
  "front_to_back_mm": 111.0,
  "action": "none needed",
  "body_area_cm2": 777.4,
  "fat_area_cm2": 384.8,
  "fat_fraction": 0.495,
  "skin_fat_hu": -101.5,
  "muscle_hu": 45.6
}
```
