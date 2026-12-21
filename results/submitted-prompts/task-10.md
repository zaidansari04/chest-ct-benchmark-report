Audit the intensity values in `train_1_a_2.nii.gz` before it is used for training. Find every group of values that is not real tissue density. For each, report what it is, how many voxels or what percentage, and where it lies. Estimate the diameter of the circular scan field from the padding. Then give a preprocessing recipe, and the mean intensity before and after it.

Number axial slices from 0 at the bottom. Right and left mean the patient's. Give the slices, units, voxel spacing and method you used, any reference values you relied on, the main limits of your answer, and the next step if one is needed. After your written answer, add one JSON block with the answer fields listed. Give numbers without units, lists in square brackets, and one of the listed options where options are shown. Use null for anything you cannot determine.

```json
{
  "padding_value": "number",
  "padding_percent": "number",
  "percent_of_nonpadding_below_minus1024": "number",
  "voxels_above_3071": "number",
  "max_value": "number",
  "min_nonpadding_value": "number",
  "bright_outliers_inside_patient": "yes | no",
  "scan_field_diameter_mm": "number",
  "mean_raw": "number",
  "mean_after_preprocessing": "number",
  "clip_low": "number",
  "clip_high": "number"
}
```

Local input files: train_1_a_2.nii.gz. The complete volumes are available in the working directory. Use the shell and image viewer to inspect them, and base your answer on the supplied scans. The supplied tools are general-purpose and provide no findings.

- Use `./python ct.py VOLUME info` for the original header and canonical RAS+ geometry.
- Use `./python ct.py VOLUME render 0:100:10 output.png --window lung` to render a contact sheet, then open the PNG with the image tool. Indices may be comma-separated or Python-style start:stop:step ranges. Available windows: soft, lung, bone. Use `render --help` for other planes, zoom crops, custom windows and output sizes.
- `./python` has nibabel, numpy, scipy and Pillow. For efficient random access use `nib.load("VOLUME.nii")` on the equivalent uncompressed file beside the original. Axial slice zero is inferior in these files. Report your measurements and uncertainty in the final answer; use null when a field cannot be determined from the evidence.
