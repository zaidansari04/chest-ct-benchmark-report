## Chest CT findings

**The dominant abnormality is right lower lobe bronchiectasis**, with bronchial wall thickening and associated small-airway inflammatory changes. There are additional bands of atelectasis or scarring, most conspicuous in the lingula.

[View the annotated CT slices and measurements](./task-09-evidence.png)

### Abnormalities

All measurements are approximate. Slice numbers increase from inferior to superior.

| Lobe | Axial slices | Findings and measurements |
|---|---|---|
| Right lower | 53–125, particularly 67–110 | Cylindrical, mildly irregular bronchiectasis, predominantly posterior and lateral basal, with thickened walls and reduced peripheral tapering. Representative inner diameter **4.2 mm** on slice 67 and approximately 3.5 mm on slice 110. |
| Right lower | 74–112, with smaller medial foci extending to 140 | Clustered centrilobular and branching tree-in-bud opacities, suggesting bronchiolitis and probable distal mucus impaction. Individual foci measure approximately 2–5 mm, including a 5 mm nodular focus on slice 93. |
| Right lower | 43–82 | Peripheral linear and wedge-shaped atelectatic/scarring changes adjoining the bronchiectatic airways. A posterior band measures approximately 18 mm on slice 67. |
| Left upper, lingula | 108–164 | Prominent irregular pleuroparenchymal band with mild local volume loss, consistent with linear atelectasis or postinflammatory scarring. **47 mm** end to end on slice 148. |
| Right middle | 118–150 | Lesser linear atelectatic changes along the fissure and medial segment. Lateral band measures 27 mm on slice 125. The middle-lobe bronchus appears relatively narrow, approximately 2 mm on slice 146. |
| Left lower | 65–103 | Minor peripheral linear and hazy opacities, favoring atelectatic or inflammatory change. A lateral basal band measures 20 mm on slice 86. |
| Left lower | 88–94 | Smooth, solid, noncalcified subpleural nodule measuring approximately **6 × 4 mm** on slice 91, mean diameter 5 mm. Its morphology favors a benign intrapulmonary lymph node. |

The anterior right hemidiaphragm is relatively elevated, approximately 40 mm above the left dome, with adjacent basal volume loss.

### Important negatives

- No pleural effusion or pneumothorax on either side.
- No significant pleural thickening or pleural mass.
- No pulmonary mass measuring 30 mm or greater.
- No lobar consolidation, cavitation or complete lobar collapse.
- No substantial emphysema, honeycombing or diffuse interstitial fibrosis.
- Patent trachea and main bronchi without a visible central obstructing mass.

### Method and limitations

- **Volume:** `train_1_a_2.nii.gz`, 512 × 512 × 303 voxels, axial slices 0–302.
- **Voxel spacing:** 0.820906 × 0.820906 × 1.000 mm.
- Reviewed axial lung and soft-tissue windows, coronal and sagittal reformats, and limited maximum- and minimum-intensity projections. Laterality was established from the NIfTI affine.
- Airway width was measured inner wall to inner wall across the short axis, excluding the bronchial wall. Band length was measured as the straight-line distance between visible endpoints.
- Bronchiectasis was assessed using established CT criteria, including lack of normal tapering and visibility within 10 mm of the pleural surface. A bronchoarterial ratio above 1 is another standard criterion, although the paired distal artery was insufficiently separable here for a reliable ratio.
- Image noise, partial-volume effects and airway obliquity introduce approximately ±1 mm uncertainty for small structures and several millimeters for band lengths. No prior imaging, clinical history or expiratory series was supplied. Chronicity and active infection cannot be established from this scan alone.

### Ranked differential diagnosis

1. **Postinfectious bronchiectasis with associated inflammatory bronchiolitis** — favored by the localized basal airway dilatation, wall thickening and scarring.
2. **Chronic or recurrent aspiration** — supported by the dependent, predominantly right-sided distribution.
3. **Chronic atypical infection, including nontuberculous mycobacteria** — possible given the bronchiectasis, small branching opacities and lingular changes.

### Follow-up

Compare with previous CT examinations and arrange clinical or pulmonary review. If there is productive cough or recurrent infection, obtain sputum cultures, including mycobacterial cultures, and assess aspiration risk. Persistent focal disease may warrant bronchoscopy to exclude occult obstruction.

For the incidental 5 mm mean-diameter nodule, Fleischner Society 2017 guidance generally permits no routine follow-up in low-risk adults and optional low-dose CT at 12 months in higher-risk adults, provided the guidelines apply. A formal radiologist review is advisable before clinical decisions.

```json
{
  "airway_abnormality": "yes",
  "worst_lobe": "right lower",
  "airway_slices": [54, 67, 68, 72, 80, 84, 96, 100, 110, 120],
  "airway_inner_width_mm": 4.2,
  "band_present": "yes",
  "band_lobe": "left upper (incl. lingula)",
  "band_slice": 148,
  "band_length_mm": 47.2,
  "pleural_effusion": "no",
  "pneumothorax": "no",
  "mass_3cm_or_larger": "no"
}
```
