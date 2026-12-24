# Line-Drawing Restoration for Damaged Murals with Structure-Aware Losses and a Lightweight Fourier-Convolution Network

Hassan S. Amer, T. Medhat, Mahmoud Y. Shams, Basma M. Hassan  
*Faculty of Artificial Intelligence, Kafrelsheikh University, Egypt*

> **Status:** This manuscript is currently under peer review. The **source code, evaluation scripts, and pretrained model weights will be released publicly in this repository upon publication**.

## Overview

This work addresses standalone structure-aware line-drawing inpainting for damaged murals. Our approach combines weighted binary cross-entropy (BCE), Dice, distance-transform Hausdorff, PatchGAN adversarial, and feature-matching losses with a lightweight partial-convolution, fast Fourier convolution (FFC), and depthwise-separable generator requiring `13.8 M` parameters and `≈76 GMAC` (billions of multiply–accumulate operations) at `512 × 512`.

## Dataset and Evaluation Materials

- **Public Dataset:** Experiments are conducted using the public `DhMurals1714` dataset (Li et al., 2025), available at [https://github.com/qinnzou/mural-image-inpainting](https://github.com/qinnzou/mural-image-inpainting).
- **Evaluation Resources:** The evaluation crops, fixed masks, and face/hand annotations are available from the corresponding author ([hassan.ai_0043@ai.kfs.edu.eg](mailto:hassan.ai_0043@ai.kfs.edu.eg)) on reasonable request.
