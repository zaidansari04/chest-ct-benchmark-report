Register `train_10_a_1.nii.gz` to `train_10_a_2.nii.gz` using anatomy and header geometry. For three landmarks (the carina, the top of the lung apices, and the lowest slice containing right lung) give the slice in each file and the z coordinate in mm. Give the right lung's height in mm. State the index mapping between the files (`train_10_a_2.nii.gz` index = factor × `train_10_a_1` index) along z and in-plane. Verify it by resampling and reporting the voxel-wise correlation.

Number axial slices from 0 at the bottom. Right and left mean the patient's. Give the slices, units, voxel spacing and method you used, any reference values you relied on, the main limits of your answer, and the next step if one is needed. After your written answer, add one JSON block with the answer fields listed. Give numbers without units, lists in square brackets, and one of the listed options where options are shown. Use null for anything you cannot determine.

```json
{
  "carina_slice_a_1": "number",
  "carina_slice_a_2": "number",
  "carina_z_mm": "number",
  "apex_slice_a_1": "number",
  "apex_slice_a_2": "number",
  "right_base_slice_a_1": "number",
  "right_base_slice_a_2": "number",
  "right_lung_height_mm": "number",
  "z_index_factor": "number",
  "inplane_index_factor": "number",
  "correlation": "number"
}
```

Local input files: train_10_a_1.nii.gz, train_10_a_2.nii.gz. The complete volumes are available in the working directory. Use the shell and image viewer to inspect them, and base your answer on the supplied scans. The supplied tools are general-purpose and provide no findings.

- Use `./python ct.py VOLUME info` for the original header and canonical RAS+ geometry.
- Use `./python ct.py VOLUME render 0:100:10 output.png --window lung` to render a contact sheet, then open the PNG with the image tool. Indices may be comma-separated or Python-style start:stop:step ranges. Available windows: soft, lung, bone. Use `render --help` for other planes, zoom crops, custom windows and output sizes.
- `./python` has nibabel, numpy, scipy and Pillow. For efficient random access use `nib.load("VOLUME.nii")` on the equivalent uncompressed file beside the original. Axial slice zero is inferior in these files. Report your measurements and uncertainty in the final answer; use null when a field cannot be determined from the evidence.
