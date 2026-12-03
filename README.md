# Cet.CT-Views

## Overview

Cet.CT-Views is a curated collection of multi-view anatomical image datasets derived from postmortem computed tomography (PMCT) scans distributed through the Cet.CT-Bank initiative.

The collection provides standardized anatomical renderings generated from real cetacean CT-derived three-dimensional reconstructions. Each specimen is represented by multiple viewpoints, facilitating reproducible computer vision, photogrammetry, and artificial intelligence workflows.

Cet.CT-Views was developed to expand the utility of Cet.CT-Bank beyond imaging repositories and enable the creation of machine learning resources, visual datasets, and training collections suitable for modern AI applications.

## Applications

Cet.CT-Views may be used for:

- Computer Vision
- Machine Learning
- Deep Learning
- LoRA Training
- Generative AI Research
- Photogrammetry
- Neural Radiance Fields (NeRF)
- Gaussian Splatting
- Synthetic Dataset Development
- Anatomical Visualization
- Educational Resources

## Dataset Structure

```text
Cet.CT-Views
│
├── CET1147
├── CET1260
├── CETXXXX
├── ...
│
└── README.md
```

Each specimen folder contains a curated set of anatomical views.

```text
CET1260
│
├── images
│   ├── dorsal0001.png
│   ├── ventral0001.png
│   ├── rostral0001.png
│   ├── caudal0001.png
│   ├── left_lateral0001.png
│   ├── right_lateral0001.png
│   ├── oblique0001.png
│   └── ...
│
└── metadata.json
```

## Image Generation Workflow

The source geometry originates from PMCT-derived three-dimensional reconstructions available through Cet.CT-Bank (https://suarez-santanacm.github.io/CET.CT-Bank/).

To improve visual realism and produce anatomically meaningful image datasets for artificial intelligence applications, the renderings were enhanced through a local AI-assisted workflow.

### Models Used

- FLUX.2 Klein 9B
- Qwen 3 8B Text Encoder
- FLUX.2 VAE

These models were employed exclusively to generate surface appearance and texture information.

The underlying anatomical morphology, geometry, proportions, and structural relationships originate from the original PMCT reconstructions.

Consequently, Cet.CT-Views should be interpreted as AI-assisted anatomical visualizations derived from real cetacean specimens rather than direct photographic observations.

## Intended Use for Artificial Intelligence

The dataset has been specifically designed to support:

- LoRA training
- Vision-language model development
- Image generation workflows
- Synthetic anatomy datasets
- Anatomical recognition systems
- Photogrammetric reconstruction experiments
- Neural rendering pipelines
- Foundation model research

## Citation

If you use Cet.CT-Views in scientific work, please cite the original Cet.CT-Bank publication and the corresponding release of Cet.CT-Views.

```text
Suárez-Santana, C.M., Consoli, F.M.A., Alonso-Almorox, P. et al. Cet.CT-Bank: A Postmortem Computed Tomography Imaging Data of Stranded Cetaceans from the Canary Islands. Sci Data 13, 1538 (2026). https://doi.org/10.1038/s41597-026-07896-8
```

## License

### Creative Commons Attribution 4.0 International (CC BY 4.0)

This dataset is made available under the Creative Commons Attribution 4.0 International License.

You are free to:

- Share
- Copy
- Redistribute
- Adapt
- Remix
- Transform
- Build upon the material
- Train machine learning and artificial intelligence models
- Use the dataset for commercial and non-commercial purposes

Under the following condition:

- Appropriate credit must be given to the authors and the Cet.CT-Bank project.

License details:

https://creativecommons.org/licenses/by/4.0/

## Disclaimer

Cet.CT-Views contains AI-assisted renderings generated from PMCT-derived anatomical reconstructions.

Although every effort has been made to preserve anatomical fidelity, these images are intended primarily as visualization and machine learning resources.

For quantitative anatomical studies, morphometric analyses, segmentation validation, or biological measurements, users should refer to the original CT datasets distributed through Cet.CT-Bank.

## Project Website

https://suarez-santanacm.github.io/CET.CT-Bank/
