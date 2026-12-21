Quantify the lung disease in `train_10_a_1.nii.gz`. Segment both lungs so that hazy and dense areas stay inside the mask. Report total and per-lung volume, mean lung density, and the percentage of lung volume in three bands: below −750 HU (normally aerated), −750 to −300 HU (ground-glass range), and −300 HU or above (dense: consolidation plus vessels). Say how the sharp 1024-matrix reconstruction affects these numbers and what a normal lung would show.

Number axial slices from 0 at the bottom. Right and left mean the patient's. Give the slices, units, voxel spacing and method you used, any reference values you relied on, the main limits of your answer, and the next step if one is needed. After your written answer, add one JSON block with the answer fields listed. Give numbers without units, lists in square brackets, and one of the listed options where options are shown. Use null for anything you cannot determine.

```json
{
  "total_volume_l": "number",
  "right_volume_l": "number",
  "left_volume_l": "number",
  "mean_lung_hu": "number",
  "percent_below_minus750": "number",
  "percent_minus750_to_minus300": "number",
  "percent_minus300_or_above": "number",
  "both_lungs_abnormal": "yes | no"
}
```

Local input files: train_10_a_1.nii.gz. The complete volumes are available in the working directory. Use the shell and image viewer to inspect them, and base your answer on the supplied scans. The supplied tools are general-purpose and provide no findings.

- Use `./python ct.py VOLUME info` for the original header and canonical RAS+ geometry.
- Use `./python ct.py VOLUME render 0:100:10 output.png --window lung` to render a contact sheet, then open the PNG with the image tool. Indices may be comma-separated or Python-style start:stop:step ranges. Available windows: soft, lung, bone. Use `render --help` for other planes, zoom crops, custom windows and output sizes.
- `./python` has nibabel, numpy, scipy and Pillow. For efficient random access use `nib.load("VOLUME.nii")` on the equivalent uncompressed file beside the original. Axial slice zero is inferior in these files. Report your measurements and uncertainty in the final answer; use null when a field cannot be determined from the evidence.
