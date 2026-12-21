Audit what `train_10_a_2.nii.gz` covers. Give the scan's height in mm and the anatomy at its top and bottom slices. For the lungs, heart, spleen and each kidney, say whether it is fully imaged, partly imaged or absent. Then report the length of each kidney, the mean liver density, and whether there is hydronephrosis (swelling from blocked urine flow) or a dense kidney stone. State which of these answers the coverage makes impossible or unreliable.

Number axial slices from 0 at the bottom. Right and left mean the patient's. Give the slices, units, voxel spacing and method you used, any reference values you relied on, the main limits of your answer, and the next step if one is needed. After your written answer, add one JSON block with the answer fields listed. Give numbers without units, lists in square brackets, and one of the listed options where options are shown. Use null for anything you cannot determine.

```json
{
  "scan_height_mm": "number",
  "lungs": "full | partial | absent",
  "heart": "full | partial | absent",
  "spleen": "full | partial | absent",
  "right_kidney": "full | partial | absent",
  "left_kidney": "full | partial | absent",
  "kidney_length_measurable": "yes | no",
  "liver_hu": "number",
  "hydronephrosis": "yes | no",
  "dense_stones": "yes | no"
}
```

Local input files: train_10_a_2.nii.gz. The complete volumes are available in the working directory. Use the shell and image viewer to inspect them, and base your answer on the supplied scans. The supplied tools are general-purpose and provide no findings.

- Use `./python ct.py VOLUME info` for the original header and canonical RAS+ geometry.
- Use `./python ct.py VOLUME render 0:100:10 output.png --window lung` to render a contact sheet, then open the PNG with the image tool. Indices may be comma-separated or Python-style start:stop:step ranges. Available windows: soft, lung, bone. Use `render --help` for other planes, zoom crops, custom windows and output sizes.
- `./python` has nibabel, numpy, scipy and Pillow. For efficient random access use `nib.load("VOLUME.nii")` on the equivalent uncompressed file beside the original. Axial slice zero is inferior in these files. Report your measurements and uncertainty in the final answer; use null when a field cannot be determined from the evidence.
