# Hybrid Medical Image Denoising Using Anisotropic Diffusion and DnCNN

A hybrid image-denoising approach for PET- and CT-style medical images, combining PDE-based **Perona–Malik Anisotropic Diffusion** with a **17-layer Denoising Convolutional Neural Network (DnCNN)**.

The project explores edge-preserving noise reduction followed by residual noise estimation using a deep convolutional network. The experiments evaluate denoising performance under simulated combined Poisson–Gaussian noise.

## Project Pipeline

![Hybrid denoising pipeline](assets/01_hybrid_pipeline_architecture.jpeg)

1. Start with clean reference images.
2. Inject combined Poisson–Gaussian noise to create noisy inputs.
3. Apply Perona–Malik anisotropic diffusion as an edge-preserving filtering stage.
4. Pass the filtered image through the 17-layer residual DnCNN.
5. Evaluate the enhanced output against the clean reference using PSNR and SSIM.

## DnCNN Architecture

The DnCNN component estimates the residual noise. The estimated noise is subtracted from the input, followed by clamping to the valid image range.

![17-layer DnCNN architecture](assets/02_dncnn_17_layer_architecture.jpeg)

## Experimental Setup

- **Image modalities/experiments:** CT and PET-style denoising configurations.
- **Noise model:** Combined Poisson–Gaussian noise.
- **Noise levels:** 5%, 10%, 15%, 20%, 25% and 30%.
- **Evaluation metrics:** Peak Signal-to-Noise Ratio (PSNR) and Structural Similarity Index (SSIM).
- **Evaluation set:** 50 images per noise level, as reported in the project thesis.
- **Comparison methods:** Median filtering, Gaussian blur, BM3D, anisotropic diffusion, standalone DnCNN and RED-Net.

> **Dataset and scope note:** The project thesis reports using histopathological images as surrogate inputs for PET/CT-style experiments, with noise synthetically introduced. These results should therefore be understood as experimental denoising results on surrogate images, not clinical validation on actual PET/CT scanner acquisitions.

## Results

### CT and PET Performance Summary

The following figure compares noisy and hybrid-denoised PSNR/SSIM across the evaluated noise levels and summarizes the gains.

![CT and PET comprehensive performance summary](assets/03_ct_pet_performance_summary.png)

### PSNR Improvement by Noise Level

![PSNR improvement versus noise level](assets/04_psnr_gain_by_noise_level.png)

### CT PSNR and SSIM Improvement Heatmap

![CT PSNR and SSIM improvement heatmap](assets/05_ct_psnr_ssim_improvement_heatmap.jpeg)

### CT Baseline Comparison at 20% Noise

At 20% simulated CT noise, the proposed hybrid method reports **30.59 dB PSNR** and **0.7421 SSIM** in the thesis comparison.

![CT baseline comparison at 20 percent noise](assets/06_ct_baseline_comparison_table.png)

### CT Metrics by Noise Level

| Noise level | Noisy PSNR | Hybrid PSNR | Noisy SSIM | Hybrid SSIM | PSNR gain | SSIM gain |
|---:|---:|---:|---:|---:|---:|---:|
| 5%  | 34.17 | 36.94 | 0.866 | 0.948 | +2.77 dB | +0.082 |
| 10% | 28.27 | 33.32 | 0.669 | 0.881 | +5.05 dB | +0.212 |
| 15% | 24.85 | 30.57 | 0.512 | 0.800 | +5.72 dB | +0.288 |
| 20% | 22.48 | 30.59 | 0.399 | 0.742 | +8.11 dB | +0.343 |
| 25% | 20.67 | 30.14 | 0.319 | 0.676 | +9.47 dB | +0.357 |
| 30% | 19.25 | 29.35 | 0.262 | 0.620 | +10.10 dB | +0.358 |

![CT metrics table](assets/07_ct_metrics_by_noise_level.png)

### PET Metrics by Noise Level

| Noise level | Noisy PSNR | Hybrid PSNR | Noisy SSIM | Hybrid SSIM | PSNR gain | SSIM gain |
|---:|---:|---:|---:|---:|---:|---:|
| 5%  | 39.60 | 43.12 | 0.950 | 0.982 | +3.52 dB | +0.032 |
| 10% | 33.59 | 42.47 | 0.826 | 0.979 | +8.88 dB | +0.153 |
| 15% | 29.99 | 40.46 | 0.666 | 0.952 | +10.47 dB | +0.286 |
| 20% | 27.42 | 38.52 | 0.513 | 0.918 | +11.10 dB | +0.405 |
| 25% | 25.46 | 36.73 | 0.390 | 0.885 | +11.26 dB | +0.495 |
| 30% | 23.88 | 34.71 | 0.296 | 0.831 | +10.83 dB | +0.535 |

![PET metrics table](assets/08_pet_metrics_by_noise_level.png)

### Visual Denoising Comparisons

**15% simulated noise**

![Original, noisy and filtered image comparison at 15 percent noise](assets/09_visual_denoising_comparison_15_percent.jpeg)

**30% simulated noise**

![Original, noisy and filtered image comparison at 30 percent noise](assets/10_visual_denoising_comparison_30_percent.jpeg)

## Key Observations

- For the CT experiment, the largest reported PSNR gain is **10.10 dB** at 30% noise, with an SSIM gain of **0.358**.
- For the PET experiment, the largest reported PSNR gain is **11.26 dB** at 25% noise.
- The largest reported PET SSIM gain is **0.535** at 30% noise.
- In the reported CT comparison at 20% noise, the hybrid approach scores higher than the listed traditional and deep-learning baselines.

## Technologies and Methods

- Python
- PyTorch
- OpenCV
- NumPy
- scikit-image
- Pandas
- Matplotlib
- Perona–Malik Anisotropic Diffusion
- DnCNN
- PSNR and SSIM evaluation

## Repository Contents

```text
.
├── README.md
├── assets/
│   ├── 01_hybrid_pipeline_architecture.jpeg
│   ├── 02_dncnn_17_layer_architecture.jpeg
│   ├── 03_ct_pet_performance_summary.png
│   ├── 04_psnr_gain_by_noise_level.png
│   ├── 05_ct_psnr_ssim_improvement_heatmap.jpeg
│   ├── 06_ct_baseline_comparison_table.png
│   ├── 07_ct_metrics_by_noise_level.png
│   ├── 08_pet_metrics_by_noise_level.png
│   ├── 09_visual_denoising_comparison_15_percent.jpeg
│   └── 10_visual_denoising_comparison_30_percent.jpeg
├── results/
└── src/
```

The `results/` and `src/` directories above indicate suggested locations for implementation outputs and source code; retain the actual structure of your repository when integrating this README.

## Academic Project

B.Tech Final-Year Group Project  
Electronics and Communication Engineering  
Govind Ballabh Pant Institute of Engineering and Technology, Pauri, India

