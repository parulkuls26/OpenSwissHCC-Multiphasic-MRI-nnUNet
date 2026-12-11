
# Multiphasic MRI-Based Hepatocellular Carcinoma Segmentation Using nnU-Net v2

## Project Overview

This independent computational research project investigates the reproducibility of the venous-only versus multiphasic MRI ablation described by Sgourakis (2026), using OpenSwissHCC and nnU-Net v2.

It constitutes a partial methodological reproduction and computational feasibility study, rather than a validated segmentation model or a full reproduction of the original 3D experiment.


## Complete Project Report

**[View the complete project report (MRIfinal.pdf)](./MRIfinal.pdf)**

The complete report contains the Python implementation, computational methodology, experimental outputs, quality-control analyses, training logs, additional visualisations, conclusions and methodological limitations.

## Objectives

- Establish a patient-level HCC cohort and audit MRI availability.
- Apply released arterial-to-venous registration transforms and verify image and mask geometry.
- Construct HCC-specific binary segmentation masks.
- Compare venous-only and arterial–venous inputs using identical patient-level splits.
- Assess feasibility and limitations of local Apple Silicon training.

## Dataset and Cohort

| Characteristic | Full cohort | Experimental cohort |
|---|---:|---:|
| Patients | 132 | 44 |
| HCC-positive | 63 | 39 |
| HCC-negative | 69 | 5 |
| Annotated HCC lesions | 97 | 62 |
| HCC-positive proportion | 47.7% | 88.6% |

The experimental cohort comprises sub-001 through sub-044. HCC status was established from explicit reported lesion counts and checked against lesion-level annotations.

All 44 selected patients had arterial and venous MRI. The subset is enriched for HCC and is not representative of the full cohort.

## Experimental Design

| Configuration | Input channels | Target |
|---|---|---|
| Dataset804 | Venous MRI | Binary HCC mask |
| Dataset805 | Venous MRI + pairwise-registered arterial MRI | Binary HCC mask |

Identical five-fold stratified patient-level splits were generated with random seed 42.

Only fold 0 (35 training and 9 validation patients) was trained and evaluated for each configuration. The remaining folds were defined but not evaluated.

## Computational Workflow

1. Audit metadata, HCC status, imaging files and available registration parameters.
2. Apply released rigid Euler and nonrigid B-spline pairwise transformations using ITK-Elastix/Transformix.
3. Resample MRI intensities using cubic B-spline interpolation and categorical masks using nearest-neighbour interpolation.
4. Explore groupwise registration and troubleshoot physical-coordinate metadata.
5. Generate HCC-specific masks in venous reference geometry and assess dimensions, affines, orientation and binary label integrity.
6. Investigate discrepancies between tumour annotations and automated liver masks.
7. Construct nnU-Net datasets, generate plans and preprocess images.
8. Establish identical stratified patient-level splits and train both 2D configurations.
9. Compare final validation mean foreground Dice and assess computational feasibility.

## Registration and Annotation Quality Control

### Figure 1. Initial Exploratory Groupwise Registration Failure

![Initial groupwise registration failure](./initial_registration_failure.png)

The arterial image appeared black despite matching spatial metadata. This illustrates why geometry checks alone cannot establish successful anatomical registration.

---

### Figure 2. Corrected Exploratory Groupwise Registration

![Corrected groupwise registration](./corrected_arterial_venous_registration.png)

Preserving the physical direction matrix during 4D image construction recovered nonempty arterial image content.

Visual inspection supports further assessment but does not establish quantitative registration accuracy. This exploratory groupwise procedure was not used to construct the final multiphasic training dataset.

---

### Figure 3. HCC Annotation Verification

![HCC annotation verification](./HCC_annotation_verification.png)

Transformed HCC annotations (red contours) on venous-phase MRI for sub-001, sub-002, sub-015 and sub-030.

---

### Figure 4. Annotation Discrepancy Investigation

![Annotation discrepancy in sub-012](./sub012_annotation_discrepancy.png)

Automated liver boundary (green) and HCC annotation (red) for sub-012, slice 29.

Approximately 1.96% of the HCC mask overlapped the automated liver mask. The discrepancy remains unresolved and does not establish which annotation is inaccurate.

---

## Model Configuration

| Parameter | Setting |
|---|---|
| Framework | nnU-Net v2 |
| Configuration | 2D |
| Patch size | 320 × 320 |
| Batch size | 2 |
| Training duration | 10 epochs per model |
| Evaluated fold | 0 |
| Hardware | Apple Silicon Mac, 16 GB unified memory |
| Acceleration | PyTorch MPS |

## Preliminary Results

| Configuration | Mean foreground validation Dice |
|---|---:|
| Dataset804: venous only | 0.0000 |
| Dataset805: venous + arterial | 0.0362 |

Both models completed training and validation, establishing that the pipeline is operational.

Both Dice scores indicate poor segmentation performance. The numerical difference does not establish an incremental benefit of arterial MRI. Model convergence was not established.

## Computational Feasibility

A preliminary benchmark of approximately 88 seconds per epoch was used to estimate sequential training time for two configurations across five folds.

| Epochs per model per fold | Estimated training time |
|---:|---:|
| 50 | 12.2 hours |
| 100 | 24.4 hours |
| 250 | 61.1 hours |
| 1,000 | 244.4 hours |

These are conditional estimates, not measured end-to-end runtimes. Actual logged epoch durations varied substantially.

Estimates exclude preprocessing, validation, checkpointing and other overhead, and do not apply to 3D training.

## Limitations

- Restricted, HCC-enriched cohort and only one evaluated fold.
- Short training duration, unestablished convergence and poor segmentation performance.
- 2D rather than the original 3D configuration.
- Residual registration uncertainty and unresolved sub-012 annotation discrepancy.
- Dataset-wide planning and preprocessing before fold-specific training may incorporate validation-case information into preprocessing statistics.
- Limited HCC-negative cases and need for explicit empty-mask evaluation rules.
- No comprehensive boundary, volumetric or lesion-level evaluation, statistical uncertainty estimates or external validation.

## Future Directions

- GPU-accelerated training using high-performance computing infrastructure.
- Extended training and complete five-fold cross-validation.
- Reproduction of the original 3D nnU-Net configuration.
- Quantitative assessment of arterial-to-venous registration accuracy.
- Systematic investigation of tumour and liver annotation discrepancies.
- Comprehensive segmentation evaluation using:
  - Dice Similarity Coefficient (DSC)
  - Intersection over Union (IoU)
  - Precision and recall
  - Specificity
  - 95th percentile Hausdorff Distance (HD95)
  - Average Symmetric Surface Distance (ASSD)
  - Relative tumour volume error
  - Lesion-level detection sensitivity
  - False-positive lesions per patient
- Paired patient-level comparisons with confidence intervals.
- Exploration of foundation models, including SAM and MedSAM2.
- External validation using independent medical imaging datasets.
- Downstream radiomics and radiogenomics applications.

## Technical Competencies Demonstrated

### Medical Image Processing

- NIfTI image processing
- Multiphasic MRI analysis
- Rigid and nonrigid image registration
- Spatial transformations and physical-coordinate systems
- Image resampling and interpolation
- Anatomical orientation and affine verification
- Segmentation mask construction
- Annotation quality control

### Machine Learning and Deep Learning

- Supervised deep learning
- Biomedical semantic segmentation
- Convolutional neural networks
- nnU-Net v2 dataset configuration and preprocessing
- Multi-channel deep learning inputs
- Stratified patient-level cross-validation design
- Comparative model evaluation
- Computational benchmarking
- Apple Silicon GPU acceleration

### Technologies

- Python
- NumPy
- pandas
- NiBabel
- ITK-Elastix
- Transformix
- PyTorch
- nnU-Net v2
- scikit-learn
- Matplotlib
- Jupyter Notebook


## Data Availability and Attribution

- Dataset: [OpenSwissHCC (Zenodo)](https://doi.org/10.5281/zenodo.21992461)
- Dataset licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

MRI visualisations and reference annotations are derived from OpenSwissHCC.

Registration, resampling, mask construction, analytical overlays and model training were performed for this independent project.

The original dataset creators are gratefully acknowledged.

## References

1. Sgourakis, G. (2026). Hepatocellular carcinoma segmentation on MRI: Five-fold ATLAS benchmarking, phase-wise external stress testing, and multiphasic OpenSwissHCC ablation. *Tomography*.  
   https://doi.org/10.3390/tomography12090133

2. Cazzagon, V., et al. (2026). A multiparametric liver MRI dataset with multiple tumor and liver segmentations of pre-treatment hepatocellular carcinomas. *Scientific Data*.  
   https://doi.org/10.1038/s41597-026-08506-3

3. OpenSwissHCC dataset. Zenodo.  
   https://doi.org/10.5281/zenodo.21992461

4. Isensee, F., et al. (2021). nnU-Net: A self-configuring method for deep learning-based biomedical image segmentation. *Nature Methods*, 18, 203–211.  
   https://doi.org/10.1038/s41592-020-01008-z

5. Klein, S., et al. (2010). elastix: A toolbox for intensity-based medical image registration. *IEEE Transactions on Medical Imaging*, 29, 196–205.  
   https://doi.org/10.1109/TMI.2009.2035616

6. Shamonin, D. P., et al. (2014). Fast parallel image registration on CPU and GPU for diagnostic classification of Alzheimer's disease. *Frontiers in Neuroinformatics*, 7, 50.  
   https://doi.org/10.3389/fninf.2013.00050

7. Paszke, A., et al. (2019). PyTorch: An imperative style, high-performance deep learning library. *NeurIPS*.  
   https://arxiv.org/abs/1912.01703

8. Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research*, 12, 2825–2830.  
   https://jmlr.org/papers/v12/pedregosa11a.html

## Software and Documentation

- [nnU-Net](https://github.com/MIC-DKFZ/nnUNet)
- [ITK-Elastix](https://github.com/InsightSoftwareConsortium/ITKElastix)
- [PyTorch](https://pytorch.org/)
- [NiBabel](https://nipy.org/nibabel/)
- [scikit-learn](https://scikit-learn.org/)

## Research Disclaimer

This independent computational project is intended for research and educational purposes and is not validated for clinical use.

## Author

**Dr. Parul Kulshreshtha, PMP**  
PhD Biotechnology  
MSc Cancer Genomics and Data Science  
Machine Learning Researcher
