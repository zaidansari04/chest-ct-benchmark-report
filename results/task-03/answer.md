## Measurements

The scan shows **no convincing fatty liver, normal-range vertebral trabecular attenuation, and no low-density blood sign suggesting anemia**.

I measured the following values directly from `train_1_a_1.nii.gz`. All densities are in Hounsfield units (HU).

| Tissue | Mean HU | Sample range (HU) | Axial slices |
|---|---:|---:|---|
| Liver | 60.1 | 57.1–61.6 | 33–37, 48–52, 63–67 |
| Spleen | 52.4 | 51.1–54.2 | 33–37, 48–52, 63–67 |
| Descending aortic blood | 46.8 | 43.7–52.1 | 98–182 |
| Bilateral paraspinal muscle | 46.4 | 40.3–51.1 | 33–37, 48–52, 63–67 |
| Subcutaneous fat | −117.9 | −123.4 to −113.7 | 33–37, 48–52, 63–67 |
| T12 trabecular bone | 181.1 | 178.8–186.9 | **35**, checked on 33–37 |

### Method

- **Volume geometry:** 512 × 512 × 303 voxels, with spacing **0.8209 × 0.8209 × 1.000 mm**. Slice 0 is inferior.
- The stored intensities have a scaling slope of 1 and intercept of 0. The scan appears unenhanced, although contrast administration cannot be confirmed from the NIfTI header.
- I averaged circular regions of interest in both hepatic lobes, splenic parenchyma, bilateral paraspinal muscles and anterior subcutaneous fat. I followed the central descending aortic lumen across 85 slices, avoiding its wall.
- I identified T12 as the lowest rib-bearing vertebra and measured a 232 mm² ellipse in its anterior-central trabecular compartment, avoiding cortex, endplates and the posterior venous channel.

The ranges show variation between regional five-slice averages, with adjacent individual slices used for the vertebral check. They are descriptive measures of uncertainty.

[Annotated measurement map](./task-03-evidence.png) · [Per-slice measurements and coordinates](./roi_measurements.csv)

## Interpretation

| Assessment | Conclusion | Criteria and limitations |
|---|---|---|
| Fatty liver | **No** | Liver minus spleen is **+7.7 HU**, with a ratio of **1.15**. Common unenhanced CT criteria for appreciable steatosis include liver attenuation below 40 HU or at least 10 HU below the spleen. Neither is present. Mild steatosis can escape detection. |
| Bone density | **Normal range** | Using approximate opportunistic CT screening bands of ≤110 HU for low density, 111–160 HU for borderline density and >160 HU for reassuring density, the measured 181.1 HU is reassuring. These thresholds are principally validated at L1, so application to T12 is approximate. CT attenuation cannot establish a DXA diagnosis. |
| Anemia sign | **No** | Unenhanced aortic blood below approximately 35–40 HU can suggest anemia. The measured 46.8 HU is within the usual blood-pool range. Hydration, acquisition technique and hemoglobin concentration influence attenuation. Mild anemia remains possible. |

**Main limitations and next steps:** The images are relatively noisy, abdominal coverage is incomplete, and acquisition voltage and contrast status are unconfirmed. No immediate investigation is indicated by these measurements alone. If clinical suspicion persists, use a complete blood count for anemia, DXA for bone density, or MRI-PDFF for quantitative liver fat assessment.

```json
{
  "liver_hu": 60.1,
  "spleen_hu": 52.4,
  "aorta_blood_hu": 46.8,
  "muscle_hu": 46.4,
  "fat_hu": -117.9,
  "vertebra_hu": 181.1,
  "vertebra_slice": 35,
  "fatty_liver": "no",
  "bone_density": "normal range",
  "anemia_sign": "no"
}
```
