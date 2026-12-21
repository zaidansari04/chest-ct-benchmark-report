Read the lungs, airways and pleura in `train_1_a_2.nii.gz` as a radiologist would. List every abnormality with its lobe, slices and a measurement. Then list the important negatives. Finish with a ranked differential diagnosis for the main abnormality and a follow-up suggestion.

Number axial slices from 0 at the bottom. Right and left mean the patient's. Give the slices, units, voxel spacing and method you used, any reference values you relied on, the main limits of your answer, and the next step if one is needed. After your written answer, add one JSON block with the answer fields listed. Give numbers without units, lists in square brackets, and one of the listed options where options are shown. Use null for anything you cannot determine.

```json
{
  "airway_abnormality": "yes | no",
  "worst_lobe": "right upper | right middle | right lower | left upper (incl. lingula) | left lower | none",
  "airway_slices": "[numbers]",
  "airway_inner_width_mm": "number",
  "band_present": "yes | no",
  "band_lobe": "right upper | right middle | right lower | left upper (incl. lingula) | left lower | none",
  "band_slice": "number",
  "band_length_mm": "number",
  "pleural_effusion": "yes | no",
  "pneumothorax": "yes | no",
  "mass_3cm_or_larger": "yes | no"
}
```

Local input files: train_1_a_2.nii.gz. The complete volumes are available in the working directory. Use the shell and image viewer to inspect them, and base your answer on the supplied scans. The supplied tools are general-purpose and provide no findings.

- Use `./python ct.py VOLUME info` for the original header and canonical RAS+ geometry.
- Use `./python ct.py VOLUME render 0:100:10 output.png --window lung` to render a contact sheet, then open the PNG with the image tool. Indices may be comma-separated or Python-style start:stop:step ranges. Available windows: soft, lung, bone. Use `render --help` for other planes, zoom crops, custom windows and output sizes.
- `./python` has nibabel, numpy, scipy and Pillow. For efficient random access use `nib.load("VOLUME.nii")` on the equivalent uncompressed file beside the original. Axial slice zero is inferior in these files. Report your measurements and uncertainty in the final answer; use null when a field cannot be determined from the evidence.
