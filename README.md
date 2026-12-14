# Landscape Image Generation with GANs

A Deep Convolutional Generative Adversarial Network (DCGAN) project that learns to generate landscape images from random noise using PyTorch.

## Generated Images

Randomly generated landscape images from the trained GAN model.

<p align="center">
  <img src="gen_samples/" alt="Generated landscape images"/>
</p>

## Overview

This project explores image generation using Generative Adversarial Networks (GANs).

The model consists of two neural networks trained in an adversarial process:

- **Generator:** Generates landscape images from random latent vectors.
- **Discriminator:** Learns to distinguish real landscape images from generated images.

Through adversarial training, the Generator progressively learns to produce realistic landscape images.

## Features

- DCGAN architecture implemented with PyTorch.
- Generator and Discriminator networks.
- LHQ landscape dataset preprocessing.
- Image resizing and quantization.
- Adversarial training.
- Generated image visualization.
- Model checkpoint saving.

## Model Architecture

| Component | Configuration |
|---|---|
| Architecture | DCGAN |
| Latent Dimension | 128 |
| Input | Random noise vector |
| Output | RGB landscape image |
| Image Resolution | 64 × 64 |
| Optimizer | Adam |
| Loss Function | BCEWithLogitsLoss |

## Tech Stack

- Python
- PyTorch
- Torchvision
- NumPy
- Pillow
- Matplotlib
- tqdm

## Project Structure

```text
Landscape-Image-Generation-with-GANs/
├── gen_samples/          # Generated images
├── dataset.py            # Dataset loading
├── model.py              # GAN architecture
├── model64.py            # 64x64 GAN architecture
├── train.py              # Training script
├── resize.py             # Image resizing
├── resize_quantize.py    # Image preprocessing
├── utils.py              # Utility functions
├── main.ipynb            # Experiment notebook
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/nquocthinh002/Landscape-Image-Generation-with-GANs.git
cd Landscape-Image-Generation-with-GANs
```

### 2. Install dependencies

```bash
pip install torch torchvision numpy pillow matplotlib tqdm
```

### 3. Prepare the dataset

Prepare the LHQ dataset with the expected directory structure:

```text
dataset_LHQ_64/
├── train/
├── valid/
└── test/
```

Update the dataset path in `train.py` according to your local setup.

### 4. Train the model

```bash
python train.py
```

Generated samples and model checkpoints are saved during training.

## Training Configuration

| Parameter | Value |
|---|---:|
| Image Size | 64 × 64 |
| Latent Dimension | 128 |
| Batch Size | 256 |
| Learning Rate | 0.0002 |
| Epochs | 2000 |
| Optimizer | Adam |
| Adam Betas | (0.5, 0.999) |

Training parameters can be adjusted in `train.py` depending on available hardware.

## Author

**Nguyen Quoc Thinh**

AI Engineer Trainee | Machine Learning

GitHub: [nquocthinh002](https://github.com/nquocthinh002)
