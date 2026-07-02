cat > README.md << 'EOF'
# Class-Level Curriculum DCGAN on CIFAR-100

This project implements a class-level curriculum learning strategy for Conditional DCGAN training on CIFAR-100.

Instead of ranking individual images globally, classes are introduced gradually based on CLIP-based semantic difficulty. The curriculum follows a cumulative schedule:

- Stage 1: 10 classes
- Stage 2: 20 classes
- Stage 3: 40 classes
- Stage 4: 60 classes
- Stage 5: 100 classes

The model is trained as a conditional DCGAN where the generator receives both noise and class labels.

## Main Idea

The project explores whether semantic class-level curriculum learning improves GAN training stability and image generation quality.

CLIP is used only for class-level difficulty ordering. FID and Inception Score are calculated using the standard Inception-based torchmetrics implementation.

## Features

- CIFAR-100 class-level curriculum learning
- CLIP entropy-based class ordering
- Conditional DCGAN implementation
- Balanced class sampling within each curriculum stage
- Global FID calculation every 5 epochs
- Global Inception Score calculation every 5 epochs
- Random generated mosaics
- 5-samples-per-class generated mosaics
- Loss, FID, and IS plots
- Checkpoint saving during training

## Evaluation

The final experiment showed that class-level curriculum learning performed worse than the dynamic image-level curriculum DCGAN.

The class-level curriculum DCGAN achieved approximately:

- Best FID: around 139.90
- Final FID: around 145.29
- Best IS: around 3.77
- Final IS: around 3.56

In comparison, the dynamic curriculum DCGAN achieved a much better FID of approximately 35.

This suggests that adaptive image-level curriculum based on discriminator feedback was more effective than coarse class-level curriculum scheduling.

## Project Structure

```text
class_level_curriculum_dcgan/
│
├── README.md
├── .gitignore
├── requirements.txt
├── class_level_curriculum_dcgan.ipynb
│
└── class_level_curriculum_dcgan_outputs/
    ├── metrics/
    ├── plots/
    ├── mosaics_random/
    └── mosaics_classwise_all100/