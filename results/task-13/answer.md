**The scans register with a voxel-wise Pearson correlation of 0.98415.** Their headers specify the same physical origin and orientation, with different voxel spacings.

### Landmark measurements

Slice numbering starts at 0 inferiorly. Coordinates are scanner RAS z coordinates in millimetres.

| Landmark | `a_1` slice | `a_2` slice | z (mm) |
|---|---:|---:|---:|
| Carina | 153 | 306 | 329.80 |
| Top of both lung apices | 219 | 438 | 428.80 |
| Lowest right lung | 54 | 108 | 181.30 |

**Right lung height on matched slices is 247.5 mm**, calculated as \((219-54)\times1.5\).

The finer `a_2` reconstruction also shows a small right apical tip at slice 439 (z = 429.55 mm), giving an independent height of 248.25 mm. I used the exact corresponding slice pairs for the table and JSON.

### Registration and verification

| File | Dimensions | Voxel spacing x, y, z (mm) |
|---|---|---|
| `train_10_a_1.nii.gz` | 1024 × 1024 × 237 | 0.408203 × 0.408203 × 1.5 |
| `train_10_a_2.nii.gz` | 512 × 512 × 473 | 0.816406 × 0.816406 × 0.75 |

The original NIfTI index mapping is

- **Axial:** \(k_2=2k_1\)
- **In-plane:** \(i_2=0.5i_1,\quad j_2=0.5j_1\)

Both files have an inferior slice-centre coordinate of 100.29993 mm. Thus \(z=100.29993+1.5k_1=100.29993+0.75k_2\).

I resampled `a_1` onto the `a_2` grid using the header affines and trilinear interpolation. Pearson correlation across all 123,994,112 target voxels, using unwindowed CT intensities, was **0.98414543**.

### Method and limitations

I inspected axial lung-window images and confirmed the landmarks on coronal and sagittal reformats. I checked bronchial separation using a −500 HU threshold and contiguous aerated lung using −300 HU after 0.5 mm in-plane Gaussian smoothing.

Partial-volume effects and reconstruction noise introduce approximately one slice of endpoint uncertainty. Varying the lung threshold from −250 to −350 HU gave a height range of 247.5–249.0 mm in `a_2`. The whole-volume correlation also includes background air.

No further registration adjustment appears necessary for these measurements.

Registered NIfTI volume · [Annotated landmark images](./task-13-evidence.png) · Registration script · Landmark verification script

```json
{
  "carina_slice_a_1": 153,
  "carina_slice_a_2": 306,
  "carina_z_mm": 329.8,
  "apex_slice_a_1": 219,
  "apex_slice_a_2": 438,
  "right_base_slice_a_1": 54,
  "right_base_slice_a_2": 108,
  "right_lung_height_mm": 247.5,
  "z_index_factor": 2,
  "inplane_index_factor": 0.5,
  "correlation": 0.98414543
}
```
