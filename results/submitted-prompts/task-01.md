In `train_1_a_1.nii.gz`, survey the great vessels. At the level where the main pulmonary artery divides, measure the ascending aorta, the descending aorta and the main pulmonary artery. Measure the density of blood in the aorta and decide whether intravenous contrast was used. Report two ratios (pulmonary artery ÷ ascending aorta, and ascending ÷ descending aorta). Say whether each vessel is enlarged, and state which vascular diagnoses this scan cannot address.

Number axial slices from 0 at the bottom. Right and left mean the patient's. Give the slices, units, voxel spacing and method you used, any reference values you relied on, the main limits of your answer, and the next step if one is needed. After your written answer, add one JSON block with the answer fields listed. Give numbers without units, lists in square brackets, and one of the listed options where options are shown. Use null for anything you cannot determine.

```json
{
  "slice": "number",
  "ascending_aorta_mm": "number",
  "descending_aorta_mm": "number",
  "pulmonary_artery_mm": "number",
  "pa_to_aorta_ratio": "number",
  "ascending_to_descending_ratio": "number",
  "aorta_blood_hu": "number",
  "contrast_used": "yes | no",
  "pulmonary_artery_enlarged": "yes | no",
  "ascending_aorta_category": "normal | mildly dilated | aneurysmal"
}
```

Local input files: train_1_a_1.nii.gz. The complete volumes are available in the working directory. Use the shell and image viewer to inspect them, and base your answer on the supplied scans. The supplied tools are general-purpose and provide no findings.

- Use `./python ct.py VOLUME info` for the original header and canonical RAS+ geometry.
- Use `./python ct.py VOLUME render 0:100:10 output.png --window lung` to render a contact sheet, then open the PNG with the image tool. Indices may be comma-separated or Python-style start:stop:step ranges. Available windows: soft, lung, bone. Use `render --help` for other planes, zoom crops, custom windows and output sizes.
- `./python` has nibabel, numpy, scipy and Pillow. For efficient random access use `nib.load("VOLUME.nii")` on the equivalent uncompressed file beside the original. Axial slice zero is inferior in these files. Report your measurements and uncertainty in the final answer; use null when a field cannot be determined from the evidence.
