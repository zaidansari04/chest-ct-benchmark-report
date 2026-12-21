## Scan coverage

The scan covers **354.75 mm**, extending from the lower neck through the chest into the upper abdomen. Both kidneys are incompletely imaged.

- **Volume dimensions:** 512 × 512 × 473 voxels.
- **Voxel spacing:** 0.8164 × 0.8164 × 0.75 mm.
- **Height calculation:** 473 × 0.75 = 354.75 mm. The distance between the first and last slice centers is 354.0 mm.
- **Top slice (472):** Lower neck, larynx, lower cervical spine and shoulder girdles, above both lung apices.
- **Bottom slice (0):** Upper abdomen at approximately L2, including both renal hila, part of the right liver, pancreas and bowel.

### Organ coverage

All slice numbers increase from inferior to superior. Organ boundaries are approximate.

| Organ | Coverage | Axial slices |
|---|---|---|
| Lungs | Full | Right 107–440, left 136–439 |
| Heart | Full | Approximately 168–285 |
| Spleen | Full | Approximately 28–175 |
| Right kidney | Partial | 0–79 |
| Left kidney | Partial | 0–86 |

## Measurements and findings

| Assessment | Result | Reliability |
|---|---|---|
| Right kidney length | Cannot measure | Lower pole excluded |
| Left kidney length | Cannot measure | Lower pole excluded |
| Mean liver density | **53.8 HU** | Representative of sampled liver tissue |
| Hydronephrosis | None visible | Limited to included collecting systems |
| Dense kidney stones | None visible | Limited to included renal tissue |

**Liver measurement.** I averaged 20 circular regions of interest, each approximately 19.6 mm in diameter, across five-slice groups centered on slices 65, 90, 115, 135, 155 and 175. I sampled both lobes while avoiding major vessels and organ boundaries. Regional means ranged from 48.4 to 59.0 HU, with a standard deviation of 3.0 HU.

The sampled spleen averaged 45.3 HU. The liver measurement is compatible with the usual unenhanced liver reference of approximately 50–65 HU. Contrast administration cannot be independently confirmed from the NIfTI header.

**Renal assessment.** I reviewed axial images and coronal and sagittal reformats using soft-tissue and bone windows, supplemented by a 200 HU screening threshold for dense calculi. There was no convincing collecting-system dilation or dense calculus in the visible portions.

## Limitations and next step

The missing lower renal poles make both kidney lengths impossible to determine. Stones or obstruction elsewhere in the urinary tract cannot be excluded. The liver measurement is a sampling estimate because the inferior liver is also incompletely covered.

If complete renal assessment is clinically necessary, renal ultrasound can establish kidney lengths and assess hydronephrosis. A dedicated low-dose noncontrast urinary-tract CT is appropriate if stone disease is suspected.

Separately, the scan shows substantial bilateral patchy pulmonary opacities, particularly on slices 200–320, which warrant clinical and radiological review if not already addressed.

[Annotated scan images and measurement locations](./task-20-coverage-page-01.svg) · [Individual liver measurements](./liver-samples.csv)

The two negative renal findings in the JSON apply **only to the imaged portions**.

```json
{
  "scan_height_mm": 354.75,
  "lungs": "full",
  "heart": "full",
  "spleen": "full",
  "right_kidney": "partial",
  "left_kidney": "partial",
  "kidney_length_measurable": "no",
  "liver_hu": 53.8,
  "hydronephrosis": "no",
  "dense_stones": "no"
}
```
