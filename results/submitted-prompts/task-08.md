Segment both lungs in `train_1_a_2.nii.gz`. Include vessels inside the lung and exclude the trachea and main bronchi. Split each lung into lower, middle and upper thirds by its own height. Report each lung's volume, the mean HU of all six zones, and the mean HU of the front half versus the back half. Say which zones are densest, how much of the pattern is a normal gravity effect, and whether anything stands out.

Number axial slices from 0 at the bottom. Right and left mean the patient's. Give the slices, units, voxel spacing and method you used, any reference values you relied on, the main limits of your answer, and the next step if one is needed. After your written answer, add one JSON block with the answer fields listed. Give numbers without units, lists in square brackets, and one of the listed options where options are shown. Use null for anything you cannot determine.

```json
{
  "right_volume_l": "number",
  "left_volume_l": "number",
  "right_lower_hu": "number",
  "right_middle_hu": "number",
  "right_upper_hu": "number",
  "left_lower_hu": "number",
  "left_middle_hu": "number",
  "left_upper_hu": "number",
  "front_hu": "number",
  "back_hu": "number",
  "densest_zone": "right lower | right middle | right upper | left lower | left middle | left upper"
}
```

Local input files: train_1_a_2.nii.gz. The complete volumes are available in the working directory. Use the shell and image viewer to inspect them, and base your answer on the supplied scans. The supplied tools are general-purpose and provide no findings.

- Use `./python ct.py VOLUME info` for the original header and canonical RAS+ geometry.
- Use `./python ct.py VOLUME render 0:100:10 output.png --window lung` to render a contact sheet, then open the PNG with the image tool. Indices may be comma-separated or Python-style start:stop:step ranges. Available windows: soft, lung, bone. Use `render --help` for other planes, zoom crops, custom windows and output sizes.
- `./python` has nibabel, numpy, scipy and Pillow. For efficient random access use `nib.load("VOLUME.nii")` on the equivalent uncompressed file beside the original. Axial slice zero is inferior in these files. Report your measurements and uncertainty in the final answer; use null when a field cannot be determined from the evidence.
