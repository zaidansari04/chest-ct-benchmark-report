# Structured chest CT report

**Study:** `train_10_a_1.nii.gz`  
**Supplementary series:** `train_10_a_2.nii.gz`  
**Clinical urgency:** **Prompt — same-day clinical review recommended.**

## 1. Impression

- Bilateral multifocal ground-glass and patchy consolidative pulmonary opacities involving all five lobes, with peripheral, peribronchovascular and posterior predominance. The appearance favors **viral pneumonia, particularly COVID-19, with an organizing pneumonia pattern**.
- Mild enlargement of the main pulmonary artery, measuring approximately **33 mm**.
- Coronary artery calcification consistent with atherosclerosis.
- Small probable hepatic cyst.
- No pleural effusion or pneumothorax.

[View annotated CT images and measurements](./chest-overview-key-images.png)

## 2. Technique and geometry

The supplied volumes were reviewed in axial lung and soft-tissue windows, supplemented by coronal and sagittal reformations.

| Parameter | Primary series | Soft-tissue series |
|---|---:|---:|
| Matrix | 1024 × 1024 × 237 | 512 × 512 × 473 |
| Voxel spacing, mm | 0.4082 × 0.4082 × 1.5 | 0.8164 × 0.8164 × 0.75 |
| Axial indices | 0–236 | 0–472 |

All subsequent slice numbers refer to the primary series, numbered from inferior to superior. Corresponding soft-tissue slice numbers are twice the primary index. Laterality follows the patient's anatomy.

**Contrast:** Appears noncontrast. At slice 149, mean ascending aortic and pulmonary arterial attenuation measured approximately 43 HU and 45 HU respectively, without appreciable vascular enhancement.

## 3. Findings

### Lungs and airways

Multifocal bilateral ground-glass opacities with superimposed fine reticular thickening, curvilinear bands and areas of denser consolidation. Several opacities have rounded or perilobular configurations.

| Location | Representative slices | Appearance |
|---|---|---|
| Right lower lobe | 76–155 | Extensive posterior and basal ground-glass and confluent airspace opacities |
| Left lower lobe | 84–155 | Patchy peripheral and peribronchovascular opacities |
| Right middle lobe | 105–135 | Scattered ground-glass and bandlike opacities |
| Right upper lobe | 135–200 | Multifocal peripheral and peribronchovascular involvement |
| Left upper lobe and lingula | 115–204 | Multifocal opacities, including a peripheral focus measuring approximately 26 × 11 mm at slice 197 |

Overall involvement is visually estimated at **approximately 30–40% of the lungs**, with uncertainty from overlapping vessels and respiratory motion.

Additional findings include an approximately 5 mm densely calcified subpleural focus in the right lower lobe (slices 103–106), likely benign, and an approximately 8 mm thin-walled air cyst in the right upper lobe (slices 138–142).

The central airways are patent. No dominant pulmonary mass, convincing cavitation, established honeycombing or substantial bronchiectasis is identified.

### Pleura

- No right or left pleural effusion.
- No pneumothorax.
- No significant diffuse pleural thickening.

### Heart, mediastinum and great vessels

| Measurement | Result | Primary slice |
|---|---:|---:|
| Main pulmonary artery | 33 mm | 149 |
| Ascending aorta | 36 mm | 149 |
| Pulmonary artery/aorta ratio | 0.91 | 149 |
| Transverse cardiac width | 150 mm | 113 |
| Internal thoracic width | 278 mm | 113 |
| Approximate cardiothoracic ratio | 0.54 | 113 |

The heart is borderline enlarged. No pericardial effusion.

There is definite coronary artery calcification, particularly along the left anterior descending and circumflex coronary distributions (slices 135–141). Additional calcification is present at the aortic root near the right coronary origin (slices 128–131).

The main pulmonary artery is mildly enlarged. This finding can accompany pulmonary hypertension but is insufficient to establish that diagnosis.

No thoracic aortic aneurysm or significant mediastinal or axillary lymphadenopathy is evident. Hilar assessment is limited without contrast.

### Included upper abdomen

- A well-defined approximately **12 × 9 mm** low-attenuation focus near the hepatic dome in the left hepatic lobe (slices 81–88, best at 84). Central attenuation is approximately 0–10 HU, favoring a small cyst.
- The included liver otherwise shows no obvious major abnormality.
- Visualized gallbladder, spleen, pancreas, adrenal glands and upper portions of both kidneys appear grossly unremarkable.
- No visible hydronephrosis, ascites or free intraperitoneal air.

### Additional findings

Mild degenerative changes of the thoracic spine. No conspicuous acute destructive osseous lesion.

## 4. Ranked differential diagnosis

| Rank | Diagnosis | Supporting evidence | Evidence against or limiting certainty |
|---|---|---|---|
| 1 | **Viral pneumonia, particularly COVID-19** | Bilateral multilobar peripheral ground-glass opacities, posterior predominance, rounded and bandlike areas of consolidation, absence of effusions | Imaging is nonspecific. No clinical history or virological results are available. |
| 2 | **Organizing pneumonia**, including postinfectious disease | Perilobular and curvilinear opacities with peripheral and peribronchovascular distribution | No temporal imaging or clinical history to establish the cause. This pattern can coexist with viral pneumonia. |
| 3 | **Other atypical infectious pneumonia** | Multifocal ground-glass and airspace disease | The distribution and lack of prominent airway-centered nodules or focal lobar consolidation favor viral or organizing disease. |
| 4 | **Cardiogenic pulmonary edema** | Borderline cardiac enlargement and some interstitial thickening | Patchy peripheral distribution, absence of pleural effusions and lack of convincing diffuse smooth septal thickening make this less likely. |

**A single definitive diagnosis cannot be established from these scans alone.**

## 5. Measurement method and reference values

- Linear measurements used image-plane pixel distances multiplied by the corresponding voxel spacing. Vascular diameters were checked on adjacent slices.
- The main pulmonary artery was measured perpendicular to its long axis near the bifurcation, using the matched soft-tissue slice 298. The measured distance was approximately 40.1 pixels × 0.8164 mm = 32.75 mm.
- The **Framingham Heart Study** adult upper reference values for main pulmonary artery diameter are approximately 29 mm in men and 27 mm in women, with a pulmonary artery/aorta ratio around 0.9. The measured diameter exceeds either sex-specific reference.
- An ascending aortic diameter of 40 mm is a commonly used adult threshold for dilation, subject to body size.
- The conventional cardiothoracic ratio reference of 0.50 is only an approximate guide on supine CT.
- Expected measurement uncertainty is approximately ±1–2 mm for the great vessels and several millimeters for ill-defined pulmonary opacities.

## 6. Limitations and recommended next steps

The examination has image noise and respiratory motion, particularly at the bases. The estimated lung involvement is approximate. Clinical history, laboratory results and prior examinations were unavailable. The apparent noncontrast technique limits assessment for pulmonary embolism, vascular lumen abnormalities and characterization of abdominal lesions. Coronary stenosis cannot be determined.

**Prompt clinical assessment is warranted** because of the extent of bilateral pulmonary disease.

- Check oxygen saturation, respiratory rate and clinical stability promptly.
- Correlate with respiratory viral testing, including SARS-CoV-2, and relevant laboratory findings.
- Seek emergency assessment for significant breathlessness, hypoxemia, chest pain or deterioration.
- Consider echocardiography if pulmonary hypertension is clinically suspected, and arrange cardiovascular risk assessment for the coronary calcification.
- Follow-up chest imaging is appropriate if symptoms or abnormalities persist.

This image-based interpretation should be confirmed by a radiologist in the clinical context.

```json
{
  "lung_opacities": "yes",
  "lungs_affected": "both",
  "pleural_effusion": "no",
  "pneumothorax": "no",
  "pulmonary_artery_mm": 33,
  "coronary_calcium": "yes",
  "contrast_used": "no",
  "single_diagnosis_certain": "no",
  "urgency": "prompt"
}
```
