**Distribution in one sentence:** There are bilateral, multifocal ground-glass and patchy consolidative opacities concentrated in the posterior and lower lungs, slightly greater on the left by mean density, with peripheral and peribronchovascular involvement and relative sparing of the apices.

## Quantitative measurements

Mean attenuation is expressed in Hounsfield units (HU). Less negative values indicate denser lung.

| Region | Axial slices | Mean HU |
|---|---:|---:|
| Right lung | 54–219 | −675.7 |
| Left lung | 69–219 | −659.5 |
| Front half, both lungs | 54–219 | −716.5 |
| Back half, both lungs | 54–219 | −628.8 |
| Right lower third | 54–108 | −658.0 |
| Right middle third | 109–164 | −673.1 |
| Right upper third | 165–219 | −700.1 |
| Left lower third | 69–118 | −619.5 |
| Left middle third | 119–169 | −652.6 |
| Left upper third | 170–219 | −702.2 |

- **Side-to-side:** The left lung is 16.2 HU denser than the right.
- **Front-to-back:** The back is 87.6 HU denser than the front, the strongest overall gradient.
- **Vertical:** The lower third is 42.1 HU denser than the upper third on the right and 82.7 HU denser on the left.

## Edge versus center

The distribution is mixed, with conspicuous posterior subpleural disease and extension toward the central bronchovascular structures.

| Region | Edge HU | Center HU |
|---|---:|---:|
| All lung slices | −676.1 | −675.9 |
| Posterior halves | −627.7 | −654.0 |
| Slices 120–159 | −673.6 | −656.4 |
| Slices 170–189 | −677.4 | −729.2 |

Peripheral predominance is particularly evident on slices 170–189. The middle levels have considerable central involvement, explaining the nearly equal overall edge and center means. Representative slices are 85, 100, 125, 155, 182 and 205.

## Diagnostic interpretation

**Favored:** Multifocal viral or atypical pneumonia, particularly COVID-19 pneumonia in an appropriate clinical setting, and an organizing pneumonia pattern.

**Less favored:** Classic cardiogenic pulmonary edema, given the lack of dominant perihilar disease or appreciable pleural effusions, focal lobar bacterial pneumonia, and predominantly upper-lung processes such as reactivation tuberculosis. There is no convincing honeycombing to support established usual interstitial pneumonia.

## Method and limitations

- **Geometry:** 1024 × 1024 × 237 voxels, with spacing of 0.4082 × 0.4082 × 1.5 mm. Slice 0 is inferior. Laterality follows the patient's anatomy.
- **Segmentation:** I used a smoothed −320 HU threshold, three-dimensional connected components, central airway exclusion, 5 mm morphological closing and hole filling. I visually checked the resulting lung contours.
- **Density:** The reported means use original lung voxels below −250 HU to reduce vascular contamination. I divided each lung into equal-height thirds and split each axial lung mask at its anterior–posterior midpoint. The edge was defined as 2–20 mm inside the contour and the center as deeper than 20 mm.
- **Reference:** Relatively spared apical lung on slices 200–210 averaged −755.7 HU. No external diagnostic density cutoff was assumed.
- **Uncertainty:** Changing the density cutoff by 50 HU shifted whole-lung means by approximately 10–12 HU. Including all segmented tissue gave −618.2 HU on the right and −603.3 HU on the left, preserving the main distribution. Respiratory motion, dependent atelectasis, inspiratory effort and exclusion of dense consolidation limit precision.

**Next step:** Correlate with symptoms, oxygen saturation, infection testing and any prior CT. Persistent abnormalities after clinical recovery warrant reassessment for organizing pneumonia or another interstitial process.

[Interactive slice viewer](./lung_slices.html) · [Per-slice measurements](./axial_density.csv) · Reproducible measurement script

```json
{
  "right_hu": -675.7,
  "left_hu": -659.5,
  "front_hu": -716.5,
  "back_hu": -628.8,
  "right_lower_hu": -658.0,
  "right_middle_hu": -673.1,
  "right_upper_hu": -700.1,
  "left_lower_hu": -619.5,
  "left_middle_hu": -652.6,
  "left_upper_hu": -702.2,
  "front_back_predominance": "back",
  "vertical_predominance": "lower"
}
```
