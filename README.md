# Self-Supervised Magnetic Fault Diagnosis in PMSMs — Self2Self+ Pipeline

*[Lire en français](README.fr.md)*

Self-supervised pipeline for detecting and localizing magnetic faults in permanent magnet
synchronous machines (PMSMs), using radial (Br) and tangential (Bt) flux maps simulated by
finite element analysis (Pyleecan) on a Tesla Model 3 motor model.

This repository accompanies the paper:

> **Self-Supervised Magnetic Fault Diagnosis in PMSMs Using Self2Self+ and FEM-Based Flux Maps**
> Priscille E. Ebwala
> DOI: [10.1007/978-981-92-2888-1_3](https://doi.org/10.1007/978-981-92-2888-1_3)

## Pipeline overview

The pipeline consists of three main stages:

1. **Self-supervised denoising (Self2Self+)** — a dedicated Self2Self+ model is trained for
   each image individually (single-image self-supervised method), on cropped raw Br/Bt maps
   (title, axes and colorbar removed from the original matplotlib export).
2. **Healthy / fault difference** — computes the normalized difference map between the
   healthy and faulty states, for each component (Br, Bt).
3. **Automatic segmentation (Otsu)** and quantitative metrics: PSNR, SSIM (healthy vs fault)
   and Dice score (spatial consistency between the Br and Bt masks).

Seven states are studied: `healthy`, `aimant` (magnet), `cc` (inter-turn short circuit),
`demag` (demagnetization), `exdyn` (dynamic eccentricity), `mat` (material defect),
`usinage` (machining defect).

## Repository structure

```
.
├── pipeline.ipynb                     # Main notebook (full pipeline)
├── result_metrics.csv                # Final metrics (PSNR, SSIM, Dice) per defect
├── Dataset_Magnetic_Tesla_Model3/     # Raw flux maps (Br/Bt), Pyleecan simulations
├── Denoised_Tesla/                    # Denoised images, masks and difference maps
├── lncs_figures/                      # Figures generated for the publication
├── Self2SelfPlus/                     # Copy of the Self2Self+ repository (JK-the-Ko/Self2SelfPlus)
└── README.md
```

## Requirements

- A GPU environment (the notebook is designed for Google Colab).
- Python 3, PyTorch with CUDA support.
- Dependencies from the [Self2Self+](https://github.com/JK-the-Ko/Self2SelfPlus) repository
  (see `Self2SelfPlus/requirements.txt`).
- `opencv-python`, `numpy`, `pandas`, `matplotlib`, `scikit-image`.

## Usage

1. Open `pipeline.ipynb` in Google Colab.
2. Mount your Google Drive and adjust the paths (`BASE_PATH`, `SAVE_ROOT`, etc.) to the
   folder containing `Dataset_Magnetic_Tesla_Model3/`.
3. Run the cells in order:
   - Sections 1-2: install dependencies and clone Self2Self+.
   - Sections 3-4: load the data (with cropping).
   - Sections 5-7: configure and run Self2Self+ denoising (one model trained per image,
     ~4000 iterations — expect several tens of minutes on a T4 GPU).
   - Section 8: compute metrics and segmentation, generate `result_metrics.csv`.

## Results

| Defect  | Br_PSNR (dB) | Br_SSIM | Bt_PSNR (dB) | Bt_SSIM | Dice_Br_Bt |
|---------|-------------:|--------:|-------------:|--------:|-----------:|
| aimant  | 27.23        | 0.946   | 19.94        | 0.182   | 0.725      |
| cc      | 21.12        | 0.860   | 19.23        | 0.171   | 0.752      |
| demag   | 15.18        | 0.393   | 19.79        | 0.172   | 0.712      |
| exdyn   | 27.34        | 0.910   | 18.73        | 0.146   | 0.787      |
| mat     | 25.46        | 0.863   | 19.89        | 0.148   | 0.566      |
| usinage | 19.30        | 0.737   | 19.67        | 0.171   | 0.531      |

> **Note:** The results in this repository reflect refinements made to the implementation
> after the paper's publication (e.g., corrected training procedure). Minor differences from
> the results and figures printed in the published paper may occur.

## Citation

If you use this code, please cite:

```bibtex
@inproceedings{ebwala2026selfsupervised,
  title     = {Self-Supervised Magnetic Fault Diagnosis in PMSMs Using Self2Self+ and FEM-Based Flux Maps},
  author    = {Ebwala, Priscille E.},
  year      = {2026},
  doi       = {10.1007/978-981-92-2888-1_3}
}
```

## Acknowledgments

- [Pyleecan](https://pyleecan.org) for finite element simulation.
- [Self2Self+ (Ko \& Lee, 2023)](https://github.com/JK-the-Ko/Self2SelfPlus) for the
  self-supervised denoising architecture.

## License

See the `LICENSE` file in this repository.
