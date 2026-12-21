Measure heart and chest dimensions in `train_10_a_2.nii.gz`. Search slices 200–240 for the widest heart and the widest inner chest, and give both with their slices. Compute the cardiothoracic ratio two ways: widest heart ÷ widest chest, and both widths taken on the slice with the widest heart. On slice 225, also measure the distance from the back of the breastbone to the front of the spine, and compute the Haller index (inner chest width ÷ that distance). Interpret both indices and state their limits. Report the inner chest width on slice 225 separately for the Haller index.

Number axial slices from 0 at the bottom. Right and left mean the patient's. Give the slices, units, voxel spacing and method you used, any reference values you relied on, the main limits of your answer, and the next step if one is needed. After your written answer, add one JSON block with the answer fields listed. Give numbers without units, lists in square brackets, and one of the listed options where options are shown. Use null for anything you cannot determine.

```json
{
  "widest_heart_mm": "number",
  "widest_heart_slice": "number",
  "widest_chest_mm": "number",
  "widest_chest_slice": "number",
  "ratio_widest": "number",
  "chest_on_heart_slice_mm": "number",
  "ratio_same_slice": "number",
  "sternum_to_spine_mm": "number",
  "haller_index": "number",
  "heart_size": "normal | borderline or mildly enlarged | moderately enlarged | severely enlarged",
  "pectus_excavatum": "yes | no",
  "chest_on_slice_225_mm": "number"
}
```

Local input files: train_10_a_2.nii.gz. The complete volumes are available in the working directory. Use the shell and image viewer to inspect them, and base your answer on the supplied scans. The supplied tools are general-purpose and provide no findings.

- Use `./python ct.py VOLUME info` for the original header and canonical RAS+ geometry.
- Use `./python ct.py VOLUME render 0:100:10 output.png --window lung` to render a contact sheet, then open the PNG with the image tool. Indices may be comma-separated or Python-style start:stop:step ranges. Available windows: soft, lung, bone. Use `render --help` for other planes, zoom crops, custom windows and output sizes.
- `./python` has nibabel, numpy, scipy and Pillow. For efficient random access use `nib.load("VOLUME.nii")` on the equivalent uncompressed file beside the original. Axial slice zero is inferior in these files. Report your measurements and uncertainty in the final answer; use null when a field cannot be determined from the evidence.
