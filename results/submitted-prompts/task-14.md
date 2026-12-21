Compare image noise between `train_10_a_1.nii.gz` and `train_10_a_2.nii.gz`. Place a matching region in the descending aorta in each file and report the mean and standard deviation. Explain the difference using voxel size and reconstruction kernel. Show how much 2×2 in-plane averaging of `train_10_a_1` reduces the noise. Compute the percentage of lung voxels below −950 HU in each file. Say which file should be used for density thresholds, and how to prepare `train_10_a_1` for a model trained on 512-matrix scans.

Number axial slices from 0 at the bottom. Right and left mean the patient's. Give the slices, units, voxel spacing and method you used, any reference values you relied on, the main limits of your answer, and the next step if one is needed. After your written answer, add one JSON block with the answer fields listed. Give numbers without units, lists in square brackets, and one of the listed options where options are shown. Use null for anything you cannot determine.

```json
{
  "aorta_mean_hu_a_1": "number",
  "aorta_mean_hu_a_2": "number",
  "aorta_sd_a_1": "number",
  "aorta_sd_a_2": "number",
  "noise_ratio": "number",
  "aorta_sd_a_1_after_2x2": "number",
  "voxel_volume_ratio_a_1_to_a_2": "number",
  "percent_lung_below_minus950_a_1": "number",
  "percent_lung_below_minus950_a_2": "number",
  "file_for_thresholds": "train_10_a_1 | train_10_a_2"
}
```

Local input files: train_10_a_1.nii.gz, train_10_a_2.nii.gz. The complete volumes are available in the working directory. Use the shell and image viewer to inspect them, and base your answer on the supplied scans. The supplied tools are general-purpose and provide no findings.

- Use `./python ct.py VOLUME info` for the original header and canonical RAS+ geometry.
- Use `./python ct.py VOLUME render 0:100:10 output.png --window lung` to render a contact sheet, then open the PNG with the image tool. Indices may be comma-separated or Python-style start:stop:step ranges. Available windows: soft, lung, bone. Use `render --help` for other planes, zoom crops, custom windows and output sizes.
- `./python` has nibabel, numpy, scipy and Pillow. For efficient random access use `nib.load("VOLUME.nii")` on the equivalent uncompressed file beside the original. Axial slice zero is inferior in these files. Report your measurements and uncertainty in the final answer; use null when a field cannot be determined from the evidence.
