Assess the thoracic spine in `train_1_a_1.nii.gz` for abnormal bone formation. Report the side, the slice range, the greatest thickness, and how many neighboring vertebrae are bridged. Apply the Resnick criteria for diffuse idiopathic skeletal hyperostosis (DISH) one by one, and say which can and cannot be judged from this scan. Explain how you separated it from ankylosing spondylitis and from ordinary degenerative spurs.

Number axial slices from 0 at the bottom. Right and left mean the patient's. Give the slices, units, voxel spacing and method you used, any reference values you relied on, the main limits of your answer, and the next step if one is needed. After your written answer, add one JSON block with the answer fields listed. Give numbers without units, lists in square brackets, and one of the listed options where options are shown. Use null for anything you cannot determine.

```json
{
  "extra_bone": "yes | no",
  "side": "right | left | both equally | none",
  "lowest_slice": "number",
  "highest_slice": "number",
  "max_thickness_mm": "number",
  "vertebrae_bridged": "number",
  "criterion_flowing_bone_4_vertebrae": "met | not met | cannot assess",
  "criterion_disc_height_preserved": "met | not met | cannot assess",
  "criterion_no_sacroiliac_fusion": "met | not met | cannot assess",
  "overall": "DISH likely | DISH unlikely | indeterminate"
}
```

Local input files: train_1_a_1.nii.gz. The complete volumes are available in the working directory. Use the shell and image viewer to inspect them, and base your answer on the supplied scans. The supplied tools are general-purpose and provide no findings.

- Use `./python ct.py VOLUME info` for the original header and canonical RAS+ geometry.
- Use `./python ct.py VOLUME render 0:100:10 output.png --window lung` to render a contact sheet, then open the PNG with the image tool. Indices may be comma-separated or Python-style start:stop:step ranges. Available windows: soft, lung, bone. Use `render --help` for other planes, zoom crops, custom windows and output sizes.
- `./python` has nibabel, numpy, scipy and Pillow. For efficient random access use `nib.load("VOLUME.nii")` on the equivalent uncompressed file beside the original. Axial slice zero is inferior in these files. Report your measurements and uncertainty in the final answer; use null when a field cannot be determined from the evidence.
