# Vision Without Deep Learning — Environment Setup

## Prerequisites
- [Anaconda](https://www.anaconda.com/download) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html) installed
- Internet connection for package downloads

---

## Step 1 — Create a New Conda Environment

```bash
conda create -n vision-lab python=3.10 -y
```

---

## Step 2 — Activate the Environment

```bash
conda activate vision-lab
```

---

## Step 3 — Install Requirements

```bash
pip install -r requirements.txt
```

> **Note on SIFT:** If you want to use SIFT (Section 2.3 of the notebook),
> replace `opencv-python` with `opencv-contrib-python`. The two packages
> conflict, so run the following **instead of** the command above:
>
> ```bash
> pip install opencv-contrib-python>=4.8.0 scikit-image scikit-learn matplotlib numpy kaggle
> ```

---

## Step 4 — Register the Environment as a Jupyter Kernel

```bash
pip install ipykernel
python -m ipykernel install --user --name vision-lab --display-name "Python (vision-lab)"
```

---

## Step 5 — Launch Jupyter Notebook

```bash
jupyter notebook
```

Then open `vision_without_deep_learning.ipynb` and make sure the kernel
in the top-right corner is set to **Python (vision-lab)**.

---

## Step 6 — Kaggle API Setup

The notebook downloads the dataset directly from Kaggle. You need to set
up your Kaggle API token once:

1. Go to [kaggle.com](https://www.kaggle.com) → Your Profile → **Settings** → **API** → **Create New Token**
2. This downloads a `kaggle.json` file
3. Move it to the correct location:

**macOS / Linux:**
```bash
mkdir -p ~/.kaggle
mv ~/Downloads/kaggle.json ~/.kaggle/kaggle.json
chmod 600 ~/.kaggle/kaggle.json
```

**Windows (Command Prompt):**
```cmd
mkdir %USERPROFILE%\.kaggle
move %USERPROFILE%\Downloads\kaggle.json %USERPROFILE%\.kaggle\kaggle.json
```

---

## Deactivating the Environment

When you are done, deactivate the environment with:

```bash
conda deactivate
```

---

## Removing the Environment (Optional)

If you need to reset or clean up:

```bash
conda remove -n vision-lab --all -y
```
