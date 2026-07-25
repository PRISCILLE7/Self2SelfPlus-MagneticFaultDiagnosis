# Diagnostic Auto-Supervisé de Défauts Magnétiques dans les PMSM — Pipeline Self2Self+

*[Read this in English](README.md)*

Pipeline auto-supervisé pour la détection et la localisation de défauts magnétiques dans les
moteurs synchrones à aimants permanents (PMSM), à partir de cartes de flux radial (Br) et
tangentiel (Bt) simulées par éléments finis (Pyleecan) sur un modèle de moteur Tesla Model 3.

Ce dépôt accompagne l'article :

> **Self-Supervised Magnetic Fault Diagnosis in PMSMs Using Self2Self+ and FEM-Based Flux Maps**
> Priscille E. Ebwala
> DOI : [10.1007/978-981-92-2888-1_3](https://doi.org/10.1007/978-981-92-2888-1_3)

## Aperçu du pipeline

Le pipeline se compose de trois étapes principales :

1. **Débruitage auto-supervisé (Self2Self+)** — un modèle Self2Self+ dédié est entraîné pour
   chaque image individuellement (méthode single-image self-supervised), à partir des cartes
   Br/Bt brutes rognées (retrait du titre, des axes et de la colorbar de l'export matplotlib
   d'origine).
2. **Différence healthy / défaut** — calcul de la carte de différence normalisée entre l'état
   sain et l'état défectueux, pour chaque composante (Br, Bt).
3. **Segmentation automatique (Otsu)** et calcul des métriques quantitatives : PSNR, SSIM
   (healthy vs défaut) et score de Dice (cohérence spatiale entre les masques Br et Bt).

Sept états sont étudiés : `healthy`, `aimant`, `cc`, `demag`, `exdyn`, `mat`, `usinage`.

## Structure du dépôt

```
.
├── pipeline.ipynb                     # Notebook principal (pipeline complet)
├── result_metrics.csv                # Metriques finales (PSNR, SSIM, Dice) par defaut
├── Dataset_Magnetic_Tesla_Model3/     # Cartes de flux brutes (Br/Bt), simulations Pyleecan
├── Denoised_Tesla/                    # Images debruitees, masques et cartes de difference
├── lncs_figures/                      # Figures generees pour la publication
├── Self2SelfPlus/                     # Copie du depot Self2Self+ (JK-the-Ko/Self2SelfPlus)
└── README.md
```

## Prérequis

- Un environnement avec GPU (le notebook est conçu pour Google Colab).
- Python 3, PyTorch avec support CUDA.
- Dépendances du dépôt [Self2Self+](https://github.com/JK-the-Ko/Self2SelfPlus)
  (voir `Self2SelfPlus/requirements.txt`).
- `opencv-python`, `numpy`, `pandas`, `matplotlib`, `scikit-image`.

## Utilisation

1. Ouvrir `pipeline.ipynb` dans Google Colab.
2. Monter votre Google Drive et adapter les chemins (`BASE_PATH`, `SAVE_ROOT`, etc.) au
   dossier contenant `Dataset_Magnetic_Tesla_Model3/`.
3. Exécuter les cellules dans l'ordre :
   - Sections 1-2 : installation et clonage de Self2Self+.
   - Section 3-4 : chargement des données (avec recadrage).
   - Section 5-7 : configuration et débruitage Self2Self+ (un modèle entraîné par image,
     ~4000 itérations — prévoir plusieurs dizaines de minutes sur GPU T4).
   - Section 8 : calcul des métriques et segmentation, génération de `result_metrics.csv`.

## Résultats

| Défaut  | Br_PSNR (dB) | Br_SSIM | Bt_PSNR (dB) | Bt_SSIM | Dice_Br_Bt |
|---------|-------------:|--------:|-------------:|--------:|-----------:|
| aimant  | 27.23        | 0.946   | 19.94        | 0.182   | 0.725      |
| cc      | 21.12        | 0.860   | 19.23        | 0.171   | 0.752      |
| demag   | 15.18        | 0.393   | 19.79        | 0.172   | 0.712      |
| exdyn   | 27.34        | 0.910   | 18.73        | 0.146   | 0.787      |
| mat     | 25.46        | 0.863   | 19.89        | 0.148   | 0.566      |
| usinage | 19.30        | 0.737   | 19.67        | 0.171   | 0.531      |

> **Remarque :** Les résultats de ce dépôt reflètent des améliorations apportées à
> l'implémentation après la publication de l'article (par exemple, correction de la procédure
> d'entraînement). De légères différences par rapport aux résultats et figures imprimés dans
> l'article publié peuvent apparaître.

## Citation

Si vous utilisez ce code, merci de citer :

```bibtex
@inproceedings{ebwala2026selfsupervised,
  title     = {Self-Supervised Magnetic Fault Diagnosis in PMSMs Using Self2Self+ and FEM-Based Flux Maps},
  author    = {Ebwala, Priscille E.},
  year      = {2026},
  doi       = {10.1007/978-981-92-2888-1_3}
}
```

## Remerciements

- [Pyleecan](https://pyleecan.org) pour la simulation par éléments finis.
- [Self2Self+ (Ko \& Lee, 2023)](https://github.com/JK-the-Ko/Self2SelfPlus) pour l'architecture
  de débruitage auto-supervisé.

## Licence

Voir le fichier `LICENSE` du dépôt.
