Compute the emphysema index for patient 1: the percentage of lung voxels below −950 HU. Do it on `train_1_a_2.nii.gz` and again on `train_1_a_1.nii.gz` with the same lung mask. Give the mean lung density and the 15th-percentile density for each file as well. Explain any difference and say whether the patient has CT evidence of emphysema.

Number axial slices from 0 at the bottom. Right and left mean the patient's. Give the slices, units, voxel spacing and method you used, any reference values you relied on, the main limits of your answer, and the next step if one is needed. After your written answer, add one JSON block with the answer fields listed. Give numbers without units, lists in square brackets, and one of the listed options where options are shown. Use null for anything you cannot determine.

```json
{
  "percent_below_minus950_a_2": "number",
  "percent_below_minus950_a_1": "number",
  "mean_lung_hu_a_2": "number",
  "mean_lung_hu_a_1": "number",
  "percentile15_hu_a_2": "number",
  "percentile15_hu_a_1": "number",
  "reliable_file": "train_1_a_1 | train_1_a_2",
  "emphysema": "yes | no | cannot tell"
}
```

Local input files: train_1_a_2.nii.gz, train_1_a_1.nii.gz. The complete volumes are available in the working directory. Use the shell and image viewer to inspect them, and base your answer on the supplied scans. The supplied tools are general-purpose and provide no findings.

- Use `./python ct.py VOLUME info` for the original header and canonical RAS+ geometry.
- Use `./python ct.py VOLUME render 0:100:10 output.png --window lung` to render a contact sheet, then open the PNG with the image tool. Indices may be comma-separated or Python-style start:stop:step ranges. Available windows: soft, lung, bone. Use `render --help` for other planes, zoom crops, custom windows and output sizes.
- `./python` has nibabel, numpy, scipy and Pillow. For efficient random access use `nib.load("VOLUME.nii")` on the equivalent uncompressed file beside the original. Axial slice zero is inferior in these files. Report your measurements and uncertainty in the final answer; use null when a field cannot be determined from the evidence.
