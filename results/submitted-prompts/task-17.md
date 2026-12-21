Quantify coronary artery calcium in `train_10_a_2.nii.gz` using a 130 HU threshold. Report the number of separate deposits, the slices they span, the total volume in mm³, the peak HU, and an Agatston-style score corrected for this scan's slice thickness. Assign the deposits to vessels as far as you can. Explain why this is not a formal calcium score and what risk category it would roughly indicate. For the deposit count, use a minimum connected deposit volume of 1 mm³.

Number axial slices from 0 at the bottom. Right and left mean the patient's. Give the slices, units, voxel spacing and method you used, any reference values you relied on, the main limits of your answer, and the next step if one is needed. After your written answer, add one JSON block with the answer fields listed. Give numbers without units, lists in square brackets, and one of the listed options where options are shown. Use null for anything you cannot determine.

```json
{
  "coronary_calcium": "yes | no",
  "deposits": "number",
  "lowest_slice": "number",
  "highest_slice": "number",
  "total_volume_mm3": "number",
  "peak_hu": "number",
  "agatston_style_score": "number",
  "thickness_correction_factor": "number",
  "main_vessel": "left main or left anterior descending | circumflex | right coronary",
  "formal_score_valid": "yes | no",
  "rough_category": "none | mild (1\u201399) | moderate (100\u2013399) | severe (400 or more)"
}
```

Local input files: train_10_a_2.nii.gz. The complete volumes are available in the working directory. Use the shell and image viewer to inspect them, and base your answer on the supplied scans. The supplied tools are general-purpose and provide no findings.

- Use `./python ct.py VOLUME info` for the original header and canonical RAS+ geometry.
- Use `./python ct.py VOLUME render 0:100:10 output.png --window lung` to render a contact sheet, then open the PNG with the image tool. Indices may be comma-separated or Python-style start:stop:step ranges. Available windows: soft, lung, bone. Use `render --help` for other planes, zoom crops, custom windows and output sizes.
- `./python` has nibabel, numpy, scipy and Pillow. For efficient random access use `nib.load("VOLUME.nii")` on the equivalent uncompressed file beside the original. Axial slice zero is inferior in these files. Report your measurements and uncertainty in the final answer; use null when a field cannot be determined from the evidence.
