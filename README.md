# BirdLens

**See it. Hear it. Know it.**

BirdLens is a five-week project that identifies bird species from photos, recordings, or both. It combines computer vision, audio classification, model fusion, and a source-backed species knowledge platform.

This project is part of WIDS 6.0.

## Problem

Bird identification is difficult when photos are blurry or partially obscured and recordings contain noise or other species. Most tools use only one of these signals.

BirdLens explores two questions:

1. Is identification more reliable when photo and audio predictions are combined?
2. Can an identification lead to trustworthy species information instead of facts generated only from a language model's memory?

## What the project will do

- Identify bird species from a photo, an audio recording, or both.
- Compare image-only, audio-only, and fused models.
- Measure how models perform as images and audio become noisy or degraded.
- Show species profiles covering habitat, diet, behaviour, calls, and conservation status.
- Answer species questions using retrieved, cited source text and admit when an answer is not available.

## Project approach

### Image identification

Bird photos are resized and augmented, then used to fine-tune a pretrained image model such as ResNet or EfficientNet.

### Audio identification

Recordings are converted to mono, split into five-second windows, and transformed into log-mel spectrograms. A CNN classifies the windows, and predictions are averaged for each recording.

### Model fusion

The image and audio predictions can be combined using weighted probabilities, a small learned fusion layer, or optional confidence-based gating.

### Species knowledge

Species facts come from sourced Wikipedia/Wikidata text and stored profile fields. A retrieval system finds relevant passages before the app generates a short answer. Location data can be displayed using GBIF occurrence records.

## Data sources

### Bird images

- [Indian Birds Species Image Classification](https://www.kaggle.com/datasets/gpiosenka/100-bird-species) - General bird image dataset
- [iNaturalist](https://www.inaturalist.org/) - Preferred source for Indian species
- [CUB-200-2011](https://www.vision.caltech.edu/datasets/cub_200_2011/) - Backup dataset, mainly containing North American species

### Bird audio

- [Xeno-canto](https://xeno-canto.org/) - Primary source for labelled bird recordings
- [Xeno-canto bird recordings on Kaggle](https://www.kaggle.com/datasets/imoore/xenocanto-bird-recordings-dataset) - Pre-packaged recordings dataset

### Species and location data

- [Wikipedia](https://www.wikipedia.org/) - Species information
- [Wikidata](https://www.wikidata.org/) - Structured species data
- [GBIF](https://www.gbif.org/) - Open bird occurrence records
- [eBird](https://ebird.org/) - Optional seasonality data; API access may require terms and an account

The aim is to use 20 to 30 species, with at least 40 recordings and 100 photos per species where possible. Recording licences and quality ratings should be checked before use.

## Five-week plan

### Week 1: Data and foundations

- Check which species have enough photos and recordings.
- Organise images and audio with metadata and licences.
- Create the Python and PyTorch refresher exercises.
- Build and train a small photo classification baseline.
- Introduce the audio pipeline and spectrogram preparation.

**Checkpoint:** The data loads and at least one image and/or audio baseline trains end to end.

### Week 2: Single-modality models

- Fine-tune separate pretrained models for photos and audio.
- Apply augmentation and address class imbalance.
- Tune basic training settings and window length.
- Evaluate each model with top-1/top-3 accuracy, macro F1, and confusion matrices.

**Checkpoint:** Image-only and audio-only results are available on a held-out test set.

### Week 3: Fusion and robustness

- Combine species predictions using late fusion and a small learned fusion layer.
- Optionally try confidence-based gating.
- Degrade one modality at a time and compare image-only, audio-only, and fused performance.
- Test blur, occlusion, low resolution, brightness, noise, volume, and band-limited audio.
- Create robustness curves and compare confusion patterns.

**Checkpoint:** The project can clearly report when fusion helps, especially when one input is degraded.

### Week 4: Species knowledge platform

- Collect sourced habitat, diet, behaviour, call, and conservation information.
- Build species profile pages.
- Create an embedding index and grounded question-answering flow.
- Display answers with source links and say "not found" when supporting text is missing.
- Add a GBIF map and optional similar-species information.
- Connect the models to a Gradio or Streamlit app.

**Checkpoint:** A working demo accepts inputs and displays a prediction, species profile, and sourced answer.

### Week 5: Testing and delivery

- Test with real phone photos and bird recordings.
- Review difficult predictions and add a confidence warning when appropriate.
- Deploy a demo or record a complete walkthrough.
- Clean the repository and document usage.
- Prepare a short report and 2 to 3 minute demo video.

**Checkpoint:** The repository contains a working demo, final results, documentation, and a report or presentation.

## Evaluation

The main measurements will include:

- Top-1 and top-3 accuracy
- Macro F1
- Per-species performance
- Confusion matrices
- Robustness curves for degraded images and audio
- Comparison between image-only, audio-only, and fused predictions

Audio is split by recording and images are split by observer or observation. Both splits prevent different windows or observations from leaking between train and test sets. Because photos and recordings usually represent different individual birds, multimodal pairing is done at the species level.

Raw datasets and trained model weights should not be committed to GitHub.

## Tools

- Python
- PyTorch and torchvision
- torchaudio or librosa
- pandas, NumPy, and scikit-learn
- Sentence-transformers with FAISS or Chroma
- Gradio or Streamlit
- Git and GitHub
- Google Colab or Kaggle for GPU training

## Getting started

### Prerequisites

Install the following before starting:

- [Git](https://git-scm.com/downloads)
- [Python 3.10 or newer](https://www.python.org/downloads/)
- [Jupyter Notebook](https://jupyter.org/install) or Jupyter support in VS Code
- A GitHub account

You will also need an account for any dataset or API that requires one, such as Xeno-canto or Kaggle.

### Fork and clone the repository

1. Open the Bird-Lens repository on GitHub.
2. Click **Fork** in the top-right corner.
3. Choose your GitHub account and create the fork.
4. Open **your fork** and click **Code**.
5. Copy the HTTPS repository URL.
6. Open a terminal and run:

```bash
git clone https://github.com/YOUR-USERNAME/Bird-Lens.git
cd Bird-Lens
```

7. Install the Python packages you need as the project progresses:

```bash
python -m pip install jupyter pandas numpy torch torchvision matplotlib
```

For Colab or Kaggle, install packages in the notebook instead when a package is not already available.

### Keep your fork up to date

Add the original repository as the `upstream` remote:

```bash
git remote add upstream https://github.com/J-K-O-Dev/Bird-Lens.git
```

Before starting new work, update your local repository:

```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

### Create and work on a branch

Do not make direct changes to `main`. Create a separate branch for each task:

```bash
git checkout -b week1-python-exercises
```

Open the project in Jupyter or VS Code and complete your work. Download raw datasets locally; do not push images, audio files, or model weights to GitHub.

Check the files you changed:

```bash
git status
```

### Save and push your work

Add the files you want to include and create a commit:

```bash
git add .
git commit -m "Complete Week 1 Python refresher"
git push origin week1-python-exercises
```

Use a short, clear commit message that describes what changed.

### Submit a pull request

1. Open your fork on GitHub.
2. Open the **Pull requests** tab.
3. Click **New pull request**.
4. Compare the original repository's `main` branch with your new branch.
5. Add a short title and description explaining what you completed.
6. Submit the pull request for review.

Only submit notebooks or source files that you can run successfully. Do not include API keys, passwords, local datasets, virtual environments, or large model files.

### Suggested workflow

```text
Fork repository
  -> Clone your fork
  -> Create a feature branch
  -> Complete the work
  -> Commit and push
  -> Open a pull request
  -> Review and update
  -> Merge
```

## Final deliverables

- Trained image, audio, and fusion models
- Result tables and robustness plots
- A short report
- An interactive species knowledge app
- A public GitHub repository
