
# Quark1-GAN-5.5M  (From-scratch Vanilla GAN for Image Generation)


This project was created solely to gain experience.\
A **Generative Adversarial Network (GAN)** implemented from scratch in Pytorch - including custom `Linear`, `BatchNorm1d`, `LeakyReLU`, `Tanh`, `Sigmoid` and `BinaryCrossEntropy`. Trained to generate RGB face images. Model trained using GPU T4 on Google Colab.

---

## Dataset

**Primary training run:**
* CelebA (`jessicali9530/celeba-dataset` via kagglehub, resized to 32x32 RGB)

**Supported datasets:**
* Grayscale: MNIST, KMNIST, FashionMNIST
* RGB: CIFAR10, CIFAR100, SVHN, STL10
* Custom: Any directory containing `.jpg`, `.png`, `.jpeg`, `.bmp`, `.webp` images

---

## Model Configuration

| Hyperparameter| Value |Description |
| :--- | :--- | :---
|`DATASET_NAME`  | `CUSTOM (CelebA)`|
|`IMG_SIZE `    | `32`        |
|`LATENT_DIM`       | `100`          |
|`G_HIDDEN_DIMS` | `[256, 512, 1024]`|          |
|`D_HIDDEN_DIMS` | `[512, 256]`        |
|`BATCH_SIZE`    | `128`         |
|`DROPOUT`       | `0.3` | 
|`LEARNING_RATE` | `2e-4`       |
|`MAX_STEPS`     | `30000`      |

---

## Model Informations

Parameters counts       : `5,538,049` (~5.54M) | `21.12 MB` (FP32) | `10.56 MB` (FP16)

**Generator (G)**\
Parameters counts       : `3,833,088` (~3.83M) | `14.62 MB` (FP32) | `7.31 MB` (FP16) \
  ├─ Trainable Params   : `3,833,088`\
  ├─ Matrix Weights     : `3,826,688` (99.8%)\
  └─ Bias & BatchNorm parameters   : `6,400` (0.2%)

**Discriminator (D)**\
Parameters counts       : `1,704,961` (~1.70M) | `6.50 MB` (FP32) | `3.25 MB` (FP16) \
  ├─ Trainable Params   : `1,704,961`\
  ├─ Matrix Weights     : `1,704,192` (100.0%)\
  └─ Bias & BatchNorm parameters   : `769` (0.0%)

---

## Training Diagnostics

Trained for `30000` / `30000` steps on CelebA (32x32), converging closely to the theoretical Nash equilibirum ( _Loss<sub>D</sub>_ ≈ 1.386, _Loss<sub>G</sub>_ ≈ 0.693, _D(x)_ ≈ _D(G(z))_ ≈ 0.5)
| Metric  | Value | Theoretical Nash Equilibrium |
| :--- | :--- | :---
|`Discriminator Loss (Loss D)`    | `1.3755`   | `1.386`
|`Generator Loss (Loss G)`       | `0.7228`   | `0.693`
|`D(real)` - `D(x)`   | `0.4945`   | `0.5000`
|`D(fake)` - `D(G(z))` | `0.4864` | `0.5000`



![Training and Validation Loss](assets/history.png)


**Model Checkpoint:** [GAN - CelebA](https://drive.google.com/file/d/1euOVGjzrC8LxGuHtYQdcb7X-9-6eD1Bu/view?usp=sharing)


---


## Sample Generation
![Inference](assets/sample.png)
![Inference](assets/morph_slerp_120f_5s.mp4)
