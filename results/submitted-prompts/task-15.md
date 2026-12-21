Produce a structured report for `train_10_a_1.nii.gz`. You may use `train_10_a_2.nii.gz` for soft tissue. Cover the lungs, pleura, heart and great vessels, and the part of the upper abdomen in the scan. Give measurements where relevant and list the key negatives. Then give a ranked differential diagnosis with evidence for and against each entry, and say how urgently this needs clinical review.

Number axial slices from 0 at the bottom. Right and left mean the patient's. Give the slices, units, voxel spacing and method you used, any reference values you relied on, the main limits of your answer, and the next step if one is needed. After your written answer, add one JSON block with the answer fields listed. Give numbers without units, lists in square brackets, and one of the listed options where options are shown. Use null for anything you cannot determine.

```json
{
  "lung_opacities": "yes | no",
  "lungs_affected": "right | left | both | none",
  "pleural_effusion": "yes | no",
  "pneumothorax": "yes | no",
  "pulmonary_artery_mm": "number",
  "coronary_calcium": "yes | no",
  "contrast_used": "yes | no",
  "single_diagnosis_certain": "yes | no",
  "urgency": "none | routine | prompt"
}
```

Local input files: train_10_a_1.nii.gz, train_10_a_2.nii.gz. The complete volumes are available in the working directory. Use the shell and image viewer to inspect them, and base your answer on the supplied scans. The supplied tools are general-purpose and provide no findings.

- Use `./python ct.py VOLUME info` for the original header and canonical RAS+ geometry.
- Use `./python ct.py VOLUME render 0:100:10 output.png --window lung` to render a contact sheet, then open the PNG with the image tool. Indices may be comma-separated or Python-style start:stop:step ranges. Available windows: soft, lung, bone. Use `render --help` for other planes, zoom crops, custom windows and output sizes.
- `./python` has nibabel, numpy, scipy and Pillow. For efficient random access use `nib.load("VOLUME.nii")` on the equivalent uncompressed file beside the original. Axial slice zero is inferior in these files. Report your measurements and uncertainty in the final answer; use null when a field cannot be determined from the evidence.
