# 🧠 Diffusion Model Image Generation (DDPM)

This project implements a **Denoising Diffusion Probabilistic Model (DDPM)** using PyTorch to generate images by learning how to reverse a noise process.

---

## 📌 Overview

Diffusion models work in two main steps:

1. **Forward Process**  
   Gradually adds Gaussian noise to an image over multiple timesteps.

2. **Reverse Process**  
   A neural network learns to remove noise step-by-step to reconstruct the image.

---

## 📂 Project Structure

```
assignment.ipynb        # Main notebook
outputs/                # Generated images
checkpoints/            # Saved model weights
```

---

## ⚙️ Installation

Install dependencies using:

```bash
pip install torch torchvision matplotlib numpy pillow tqdm scikit-image gradio torchmetrics
```

---

## 📊 Dataset

- Uses an image dataset (e.g., CelebA or similar)
- Update dataset path in the notebook:

```python
DATA_DIR = "path/to/your/dataset"
```

---

## 🏗️ Model Architecture

- U-Net based architecture
- Sinusoidal timestep embeddings
- Encoder-decoder structure for denoising

---

## 🔁 Diffusion Process

### Forward Process
- Adds noise gradually using a predefined schedule

### Reverse Process
- Model predicts and removes noise at each timestep

---

## 🧪 Training

Example hyperparameters:

```python
EPOCHS = 10
LR = 2e-4
TIMESTEPS = 300
```

Run training inside the notebook cells.

---

## 🎨 Image Generation

After training:

```python
generated_images = model.sample()
```

Generated images are saved in the `outputs/` folder.

---

## 📈 Evaluation Metrics

- **PSNR (Peak Signal-to-Noise Ratio)**
- **SSIM (Structural Similarity Index)**

These metrics evaluate image quality.

---

## 🌐 Interactive Demo

Gradio UI allows interactive image generation:

```python
gr.Interface(fn=generate_image_gradio, inputs=..., outputs=...).launch()
```

---

## 🔄 Possible Improvements

- Train for more epochs  
- Use larger datasets  
- Add attention layers  
- Improve noise scheduling  

---

## 🧾 References

- Ho et al., *Denoising Diffusion Probabilistic Models* (2020)
- PyTorch Documentation

---

## 👨‍💻 Author

Your Name  
Course / Assignment Info
