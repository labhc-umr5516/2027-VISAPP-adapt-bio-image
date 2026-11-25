# Domain Adaptation Benchmark for Multi-site Parasite Detection in Biological Imaging

Zoe Bapt, Aline Cissé, Nicolas Faure, Christophe Ducottet

VISAPP 2027 Submission

[ Paper](submitted_version_VISAPP.pdf) [ Configuration files](#here%20add%20link%20to%20github%20repo%20with%20config%20files) [ Code](https://github.com/justinkay/aldi) [Dataset](https://zenodo.org/records/8358829)

## Abstract

Domain-Adaptive Object Detection (DAOD) aims to adapt an object detection model to a new target domain where no annotations are available. In biological imaging and particularly in parasitology, domain adaptation is challenging because there are multiple sources of variability due to the specific characteristics of the samples, their preparation, and the image acquisition setup. This can be an issue since state-of-the-art DAOD methods have been mainly evaluated and tuned on standard datasets while they are known to be very sensitive to hyperparameter values. In this paper, we thus propose a benchmarking method that leverages a parasitology dataset that was previously unused for domain adaptation purposes, combined with a rigorous methodology for evaluating approaches and assessing the impact of hyperparameter selection. We then provide a detailed comparison of four state-of-the-art DAOD methods on the proposed benchmark dataset.

## Benchmark Dataset

Existing malaria datasets are generally single-site and unsuitable for domain adaptation studies. We leverage as a multi-domains dataset, an existing multi-site dataset [(Guemas et al., 2024)](#ref-guemas2024) containing annotated microscopy images collected from several French hospital centers.

- Three domains: Montpellier (M), Rouen (R), Toulouse (T)
- Around 3000 annotated images used for experiments, ~1000 per site
- Four classes used: RBC, WBC, Platelets, Plasmodium
- Real acquisition variability across hospitals
- Differences in color distributions, object density and scale

![Dataset overview](images/fig1_colors_no_contours_light.png)

**Figure 1.** Color description of the datasets. First line corresponds to M, second is R, and last refers to T. (A) 2D histogram per domain on normalized value of blue (B/(B+R+G) in x-axis) and red (R/(B+R+G) in y-axis) of the pixels. (B) Ten most abundant colors per domain, computed with K-Means algorithm, and the number of pixels attributed to the centroids. (C) Sample images per site. (D) Sample bounding boxes: four Plasmodium infected RBC on the left, a platelet on the top right and a WBC on bottom right.

## Evaluated Methods

To ensure fair comparison, all methods were trained under a unified evaluation framework using existing code from ALDI [(Kay et al., 2025)](#ref-kay2025) with identical training conditions.

- **Adaptive Teacher (AT)**
- **Masked Image Consistency (MIC)**
- **ALDI++**
- **Aldi-YOLO**

![Dataset overview](images/fig2_archis_ppt.png)

**Figure 2.** Set-up for the four compared method displaying mechanisms used for adaptation (figures inspired from [Kay et al., 2025](#ref-kay2025)). AT: Faster-RCNN, adversarial alignment loss, hard distillation - MIC: Faster-RCNN, SADA alignment loss, hard distillation, MIC augmentations - ALDI++: Faster-RCNN, soft distillation, MIC augmentations - Aldi-YOLO: YOLOv5, adversarial alignment loss, soft distillation, MIC augmentations.

## Evaluation Protocol

We evaluate domain adaptation under a realistic setting where labels are available only for the source domain, while target-domain images remain unlabeled during training.

Experiments are conducted on all source-target pairs across the three acquisition sites. Performance is measured using AP50.

- **Baseline:** training on source data only.
- **Oracle:** training with labels from both source and target domains.
- **Adapt (Last):** evaluation of the final model checkpoint.
- **Adapt (Best):** evaluation of the checkpoint with the highest target validation performance.

This protocol allows fair comparison of adaptation methods while assessing both adaptation effectiveness and training stability.

## Results

![Dataset overview](images/fig3_comparison_AP50.png)

**Figure 3.** AP50 on target test set for Baseline, Adapt (last), Adapt (best) and Oracles, for the 6 source to target pairs (M, R & T) and the four methods (AT, MIC, ALDI++ & Aldi-YOLO).

Overall, we see that:

- ALDI++ achieves the most consistent performance.
- Aldi-YOLO remains competitive across most domain shifts.
- MIC and AT show greater sensitivity to checkpoint selection.
- Adaptation difficulty strongly depends on transfer direction.

## Training Dynamics

![Dataset overview](images/fig4_AP50_curves_all_pairs.png)

**Figure 4.** AP50 on target test set for Baseline, Adapt (last), Adapt (best) and Oracles, for the 6 source to target pairs (M, R & T) and the four methods (AT, MIC, ALDI++ & Aldi-YOLO).

Several methods reach optimal performance before the end of training. This highlights the importance of model-selection procedures and demonstrates that reported domain-adaptation gains may depend both on architecture and training protocol.

## Key Findings

- Acquisition-site variability creates substantial domain shifts & performance depends strongly on the source-target pair.
- Soft distillation contributes to more stable adaptation.
- ALDI++ and Aldi-YOLO provide the strongest overall performance.
- Standardized evaluation protocols are essential for fair comparison.

## Composition of the repository

This repository contains two main directories to reproduce our experiments:

- **`data_splits/`**  
  JSON files in COCO format defining the dataset splits for each domain.
  - **Domains:** `KM_1` (Montpellier), `KR` (Rouen), `KT` (Toulouse)
  - **Splits:** `train`, `validation`, `test`  
  Image filenames match the original dataset available on the [source website](https://zenodo.org/records/8358829).  
  These files document how images are distributed across splits and domains.

- **`config_files/`**  
  Configuration files used to train **baselines**, **adaptation models**, and **oracles** for each method.  
  They were adapted from original configuration files from [main](https://github.com/justinkay/aldi/tree/main/configs) and [extras](https://github.com/justinkay/aldi/tree/extras/configs) branches .
  To run them in your own environment, update:
  - `MODEL.WEIGHTS`: path to initialization weights.  
    Base initialization weights were downloaded from [this ALDI release](https://github.com/justinkay/aldi/releases/tag/v0.0.1), as in the original ALDI configuration files.
  - `OUTPUT_DIR`: your output directory for logs/checkpoints/results.

Additionally, for training:
- **ALDI++** and **Aldi-YOLO**: use the [**main**](https://github.com/justinkay/aldi/tree/main) branch of the ALDI repository.
- **AT** and **MIC**: use the [**extras**](https://github.com/justinkay/aldi/tree/extras) branch of the ALDI repository.

A `requirements.txt` file is available in this repository to help you install the Python dependencies, but know that everything in displayed in aldi [readme](https://github.com/justinkay/aldi/blob/extras/README.md).

All training were done using 
- CUDA Version: 13.0,  
- NVIDIA-SMI 580.65.06, 
- GPU model: NVIDIA A100-SXM4-80GB.



## To Cite

If you use this benchmark, the evaluation protocol or the released code, please cite our paper:

    @inproceedings{bapt2027daod,
      title={Domain Adaptation Benchmark for Multi-site Parasite Detection in Biological Imaging},
      author={Bapt, Zoe and Ciss{\'e}, Aline and Faure, Nicolas and Ducottet, Christophe},
      booktitle={VISAPP},
      year={2027}
    }

## Bibliography

- Guemas, E., Routier, B., Ghelfenstein-Ferreira, T., Cordier, C., Hartuis, S., Marion, B., Bertout, S., Varlet-Marie, E., Costa, D., and Pasquier, G. (2024). *Automatic patient-level recognition of four Plasmodium species on thin blood smear by a real-time detection transformer (RT-DETR) object detection algorithm: a proof-of-concept and evaluation.* Microbiology Spectrum, 12(2):e01440–23.
- Kay, J., Haucke, T., Stathatos, S., Deng, S., Young, E., Perona, P., Beery, S., and Horn, G. V. (2025). *Align and distill: Unifying and improving domain adaptive object detection.* Transactions on Machine Learning Research.

&nbsp;

    @article{kay2025aldi,
      title={Align and Distill: Unifying and Improving Domain Adaptive Object Detection},
      author={Kay, Justin and Haucke, Timm and Stathatos, Suzanne and Deng, Siqi
              and Young, Erik and Perona, Pietro and Beery, Sara and Van Horn, Grant},
      journal={Transactions on Machine Learning Research},
      year={2025}
    }

    @article{guemas2024automatic,
      title={Automatic patient-level recognition of four Plasmodium species on thin
             blood smear by a real-time detection transformer (RT-DETR) object
             detection algorithm: a proof-of-concept and evaluation},
      author={Guemas, Emilie and Routier, Bruno and Ghelfenstein-Ferreira, Th{\'e}o
              and Cordier, Camille and Hartuis, Sophie and Marion, Baptiste
              and Bertout, S{\'e}bastien and Varlet-Marie, Emmanuelle
              and Costa, Damien and Pasquier, Gr{\'e}goire},
      journal={Microbiology Spectrum},
      volume={12},
      number={2},
      pages={e01440--23},
      year={2024}
    }

