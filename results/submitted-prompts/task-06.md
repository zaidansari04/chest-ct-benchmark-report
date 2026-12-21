In `train_1_a_2.nii.gz`, profile the trachea. Measure its cross-sectional area on slices 264, 248 and 216, and the side-to-side and front-to-back widths on slice 248. Compute the tracheal index there (side-to-side ÷ front-to-back). Find the slice where the trachea divides into the main bronchi and give that slice's z coordinate in mm. Is there narrowing or a saber-sheath shape? Say how much the measurement threshold matters.

Number axial slices from 0 at the bottom. Right and left mean the patient's. Give the slices, units, voxel spacing and method you used, any reference values you relied on, the main limits of your answer, and the next step if one is needed. After your written answer, add one JSON block with the answer fields listed. Give numbers without units, lists in square brackets, and one of the listed options where options are shown. Use null for anything you cannot determine.

```json
{
  "area_264_mm2": "number",
  "area_248_mm2": "number",
  "area_216_mm2": "number",
  "side_to_side_248_mm": "number",
  "front_to_back_248_mm": "number",
  "tracheal_index_248": "number",
  "carina_slice": "number",
  "carina_z_mm": "number",
  "narrowing": "yes | no",
  "saber_sheath": "yes | no"
}
```

Local input files: train_1_a_2.nii.gz. The complete volumes are available in the working directory. Use the shell and image viewer to inspect them, and base your answer on the supplied scans. The supplied tools are general-purpose and provide no findings.

- Use `./python ct.py VOLUME info` for the original header and canonical RAS+ geometry.
- Use `./python ct.py VOLUME render 0:100:10 output.png --window lung` to render a contact sheet, then open the PNG with the image tool. Indices may be comma-separated or Python-style start:stop:step ranges. Available windows: soft, lung, bone. Use `render --help` for other planes, zoom crops, custom windows and output sizes.
- `./python` has nibabel, numpy, scipy and Pillow. For efficient random access use `nib.load("VOLUME.nii")` on the equivalent uncompressed file beside the original. Axial slice zero is inferior in these files. Report your measurements and uncertainty in the final answer; use null when a field cannot be determined from the evidence.
