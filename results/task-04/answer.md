## Findings

**DISH is likely.** There is bulky, flowing ossification along the patient's **right anterolateral thoracic spine**, following the expected course of the anterior longitudinal ligament.

| Measurement | Finding |
|---|---|
| Abnormal bone formation | Present |
| Predominant side | Right |
| Axial extent | Approximately slices **43–152** |
| Greatest thickness | **11.6 mm** at slice 77 |
| Vertebrae bridged | **5 contiguous vertebrae, T8–T12** |
| Disc spaces bridged | 4 |

The bridges cross T11–T12, T10–T11, T9–T10 and T8–T9 near slices 50, 77, 102 and 126, respectively. An additional incomplete spur extends toward T7–T8 and is included in the slice range but excluded from the bridge count.

[View the annotated CT images and thickness measurement](./task-04-evidence.png)

## Resnick–Niwayama criteria

| Criterion | Assessment | Supporting evidence |
|---|---|---|
| Flowing ossification across at least four contiguous vertebral bodies | **Met** | Five contiguous bodies are bridged. |
| Relative preservation of disc height without extensive degenerative disc disease | **Met** | Disc spaces remain relatively preserved despite mild endplate irregularities and small Schmorl nodes. No substantial disc collapse or intradiscal vacuum phenomenon. |
| Absence of facet ankylosis and sacroiliac erosions, sclerosis or fusion | **Cannot fully assess** | No convincing facet ankylosis at the bridged levels. The sacroiliac joints are outside the scan. |

The reference standard used was the original Resnick–Niwayama criteria (*Radiology*, 1976). These require at least four contiguous vertebrae and specify no minimum ossification thickness.

## Differential diagnosis

- **Ankylosing spondylitis** is less favored because the ossification is bulky, asymmetric and nonmarginal, with no convincing thin, vertical marginal syndesmophytes or widespread facet ankylosis. Sacroiliitis cannot be excluded from this examination.
- **Ordinary degenerative osteophytes** are generally more discrete, arise from individual endplate margins and commonly accompany disc narrowing. The extensive flowing bridges with comparatively preserved disc heights favor DISH. Mild coexisting degeneration is present.

## Method, limitations and next step

I reviewed axial bone-window images and sagittal, coronal and oblique reformats. The volume contains 303 axial slices with voxel spacing **0.8209 × 0.8209 × 1.000 mm**. Slice 0 is inferior. Patient laterality was verified from the NIfTI affine.

At slice 77, the radial thickness between the inner and outer margins of the ossification measured approximately 14.1 pixels, giving 11.6 mm. Estimated uncertainty is ±1–2 mm, with several slices of uncertainty at the tapering ends.

The thoracic appearance strongly supports DISH, although complete fulfillment of the classical criteria cannot be confirmed. If diagnostic distinction from inflammatory spondyloarthritis is clinically important, review existing pelvic imaging or obtain dedicated sacroiliac imaging.

```json
{
  "extra_bone": "yes",
  "side": "right",
  "lowest_slice": 43,
  "highest_slice": 152,
  "max_thickness_mm": 11.6,
  "vertebrae_bridged": 5,
  "criterion_flowing_bone_4_vertebrae": "met",
  "criterion_disc_height_preserved": "met",
  "criterion_no_sacroiliac_fusion": "cannot assess",
  "overall": "DISH likely"
}
```
