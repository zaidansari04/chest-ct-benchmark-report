# Chest CT benchmark report

20 tasks evaluated once each using GPT‑6.3‑Astra at max effort. **19 of 20 tasks passed**, including **139 of 140 critical checks**.

[Interactive dashboard](index.html) · [Task images](images/) · [Score CSV](results/scores.csv) · [Seed audit](seed-audit.json)

Download or clone this repository and open index.html in a browser to use the task filters, collapsible image galleries, and image enlargement. The HTML embeds every preview. Full-size annotated figures and saved evidence are under the corresponding task in [results](results/).

This repository contains the rendered CT previews and supporting evidence shown in the report. The source NIfTI volumes and derived NIfTI datasets remain in the original workspace. The benchmark reference answers are provisional.

## Image source

The report's CT slice previews and annotated figures were generated from four chest CT reconstructions in the [CT-RATE dataset on Hugging Face](https://huggingface.co/datasets/ibrahimhamamci/CT-RATE), released by Ibrahim Ethem Hamamci and colleagues.

**Dataset citation.** Hamamci, I. E., Er, S., Wang, C., et al. [Generalist foundation models from a multimodal dataset for 3D computed tomography](https://doi.org/10.1038/s41551-025-01599-y). *Nature Biomedical Engineering* 10, 1610–1628 (2026).

The [CT-RATE dataset card and access terms](https://huggingface.co/datasets/ibrahimhamamci/CT-RATE) describe its research-use, redistribution, and confidentiality conditions.
