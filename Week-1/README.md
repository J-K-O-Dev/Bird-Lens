# Week 1: Python Refresher & First Bird Photo CNN

**Goal:** Brush up on Python/PyTorch basics, build a small CNN, and train it on the provided bird photo dataset.  
**Checkpoint:** A working notebook that loads the bird photos, trains a CNN, and prints validation accuracy.

---

## Tasks for Week 1

1. **Complete the Python Refresher Notebook**
   - Open `notebooks/01_python_refresher.ipynb` and run/complete all exercises.
   - Covers: file paths, `pandas`, `numpy`, PyTorch tensors, and `DataLoader`.

2. **Load the Bird Photo Dataset**
   - Download the dataset from the link shared by the mentor (do **not** upload raw images to GitHub).
   - Use `torchvision.datasets.ImageFolder` and `DataLoader` to load train and validation splits.
   - Plot 6–8 sample bird images with their species labels to verify everything loaded right.

3. **Build & Train a Photo CNN**
   - Create `notebooks/02_photo_cnn_baseline.ipynb`.
   - **Option A:** Build a small custom CNN (3–4 `Conv2d` + `ReLU` + `MaxPool2d` layers + `Linear` head).
   - **Option B:** Fine-tune a pretrained `resnet18` from `torchvision.models`.
   - Train for 5–10 epochs on Colab/Kaggle GPU and log train loss, val loss, and val accuracy.

---

## What to Push to GitHub (Week 1 Checklist)
- [ ] `.gitignore` (make sure raw dataset folders and `.pth` model weights are ignored)
- [ ] `notebooks/01_python_refresher.ipynb` (completed with outputs)
- [ ] `notebooks/02_photo_cnn_baseline.ipynb` (sample image plots + training/validation accuracy logs)