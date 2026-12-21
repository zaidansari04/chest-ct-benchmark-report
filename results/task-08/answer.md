## Lung measurements

The **right lower third is the densest zone**, followed by the left middle third. There is also a posterior density increase of **46.4 HU** across both lungs.

| Patient's lung | Volume | Lower third | Middle third | Upper third |
|---|---:|---:|---:|---:|
| Right | 1.705 L | −729.3 HU | −758.6 HU | −777.2 HU |
| Left | 1.507 L | −751.4 HU | −740.3 HU | −784.2 HU |

Total segmented lung volume is **3.212 L**.

### Axial slice ranges

All ranges are inclusive, with slice 0 at the bottom.

| Lung | Lower | Middle | Upper |
|---|---|---|---|
| Right | 21–103 | 104–186 | 187–269 |
| Left | 35–109 | 110–184 | 185–259 |

### Front versus back

| Region, both lungs combined | Mean attenuation |
|---|---:|
| Front (anterior) | −785.4 HU |
| Back (posterior) | −739.0 HU |
| Posterior increase | **46.4 HU** |

## Interpretation

**Gravity accounts for a substantial part of the overall pattern.** In an apparently supine patient, dependent posterior lung normally has less air per unit volume and greater blood content, increasing attenuation.

As an internal reference, the relatively clear upper thirds show a posterior increase of **28.4 HU**. A gradient of several tens of HU is therefore plausible physiologically. The exact proportion attributable to gravity cannot be established from this single acquisition.

**The right lung base stands out.** On slices approximately **45–100**, there are widened, thick-walled bronchi with adjacent patchy and bandlike opacities, suggesting bronchiectatic change with associated atelectasis or scarring. On slices 45–74, comparing posterior lung at matched anterior–posterior depths, the right measures approximately −663 HU and the left −753 HU. This 90 HU asymmetry is difficult to explain by gravity alone.

There is also a conspicuous linear opacity in the left lingular region around slices **112–155**, which contributes to the elevated left middle-zone density.

## Method and uncertainty

- **Geometry:** 512 × 512 × 303 voxels, with spacing of 0.820906 × 0.820906 × 1.000 mm. Each voxel represents 0.673887 mm³.
- **Segmentation:** I used a lightly smoothed −350 HU threshold, three-dimensional connected components, image-guided exclusion of the trachea and main bronchi, and 10 mm morphological closing to include intrapulmonary vessels and denser tissue. I reviewed the masks in three planes and supplemented a small dense band above the right diaphragm.
- **Measurements:** Each lung was divided into equal vertical thirds independently. The anterior and posterior halves were divided at the midpoint of the combined lung depth. All means used the original, unsmoothed HU values within the masks.
- **References:** Air is approximately −1000 HU and water 0 HU. I used the clearer upper thirds and contralateral lung as internal comparisons, without applying a fixed population cutoff.
- **Uncertainty:** Alternative segmentation settings changed the volumes by approximately 0.02 L per lung and individual zone means by up to about 12 HU. The densest zone remained the right lower third. Other limitations include inspiratory effort, image noise, partial-volume effects and uncertainty at the hilar and diaphragmatic boundaries.

**Next step:** Radiologist review and comparison with prior imaging are appropriate to assess the right basal bronchiectatic and parenchymal changes, particularly if there is cough, sputum production or recurrent infection.

### Segmentation files

- Both lung masks — NIfTI
- Six-zone segmentation — NIfTI
- [Visual segmentation review](./task-08-evidence.svg)
- Reproducible measurement script

```json
{
  "right_volume_l": 1.705,
  "left_volume_l": 1.507,
  "right_lower_hu": -729.3,
  "right_middle_hu": -758.6,
  "right_upper_hu": -777.2,
  "left_lower_hu": -751.4,
  "left_middle_hu": -740.3,
  "left_upper_hu": -784.2,
  "front_hu": -785.4,
  "back_hu": -739.0,
  "densest_zone": "right lower"
}
```
