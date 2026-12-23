# K-Means Image Compression

How much of a photograph can we reconstruct from just 64 small image patches? In this [Jupyter notebook](BIL429_22061001_20061083_23060021.ipynb), we implement K-Means from scratch in NumPy and use it to compress a grayscale photograph. With 64 learned patterns, all three handwritten numbers remained readable at **32.56 dB PSNR** while the representation used **32× fewer numerical values**.

Developed by Habib Sultani, Arman Ali, and Abdullah Alrayyis for **BİL429 — Makine Öğrenmesi** at Ondokuz Mayıs University. The notebook explanations are in Turkish.

## How to run the project

You need **Git** and **Python 3** installed. Open a terminal and use the same terminal for all six steps.

### 1. Clone the repository

Download the project and enter its folder.

```bash
git clone https://github.com/Habibsultani/kmeans-image-compression.git
cd kmeans-image-compression
```

### 2. Create a Python virtual environment

This creates a local `.venv` folder for the project's Python packages.

```bash
python -m venv .venv
```

If your computer uses `python3` or `py` instead of `python`, use that command for this step.

### 3. Activate the virtual environment

Run **only the command for your terminal**.

**Windows PowerShell**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Windows Command Prompt (CMD)**

```bat
.venv\Scripts\activate.bat
```

**macOS or Linux (Bash or Zsh)**

```bash
source .venv/bin/activate
```

You should now see `(.venv)` at the start of your terminal prompt.

### 4. Install the required packages

With the environment active, run the following command and wait for installation to finish.

```bash
python -m pip install numpy matplotlib pillow scikit-learn ipykernel jupyterlab
```

### 5. Start JupyterLab

```bash
python -m jupyterlab
```

Keep the terminal open. If JupyterLab doesn't open automatically, copy the local URL printed in the terminal into your browser.

### 6. Run the notebook

1. In JupyterLab's file browser, double-click `BIL429_22061001_20061083_23060021.ipynb`. Keep `image.jpeg` in the same folder.
2. If prompted, select **Python 3 (ipykernel)** from the environment you just activated.
3. Choose **Kernel → Restart Kernel and Run All Cells** and confirm.
4. Wait for the final toy example to finish. With the included photo, the patch check in **Soru 2** should show `X shape: (4096, 64)` and a maximum reconstruction difference of `0.0`.

**Running it again?** Open a terminal in the project folder, activate the environment in step 3, then follow steps 5 and 6.

To try another JPEG or PNG, update `GORUNTU_YOLU` in Soru 1. Review the close-ups in Soru 4 before choosing `SECILEN` for the error analysis.

## How compression works

1. Resize the photo to 512 × 512 and compute grayscale brightness as `0.299R + 0.587G + 0.114B`.
2. Split the image into 4,096 non-overlapping 8 × 8 patches. Flatten each patch into a row of 64 values.
3. Learn **K** representative patches by alternating nearest-center assignments and mean updates. The implementation computes squared distances in blocks to limit memory use. It updates centers only after assigning all patches.
4. Store the learned centers and one center index per patch. To reconstruct the image, replace each index with its center and put the patches back in spatial order.

For **N** patches of **d** values each, the original holds `N × d` values and the compressed representation holds `K × d + N`. At K = 64, this reduces 262,144 values to 8,192. **The ratio counts numerical values.** Actual file sizes depend on how centers and indices are encoded.

## Results

### How many centers are enough?

With 8 × 8 patches, increasing K improved reconstruction quality at the cost of a larger center table. Lower mean squared error (MSE) and higher peak signal-to-noise ratio (PSNR) indicate closer reconstruction.

| Centers | Stored values | Compression ratio | MSE | PSNR |
|---:|---:|---:|---:|---:|
| 4 | 4,352 | 60.24× | 118.03 | 27.41 dB |
| 16 | 5,120 | 51.20× | 56.67 | 30.60 dB |
| **64** | **8,192** | **32.00×** | **36.06** | **32.56 dB** |
| 256 | 20,480 | 12.80× | 17.14 | 35.79 dB |

We selected **K = 64** because it was the smallest tested setting that preserved all three handwritten numbers. The error map shows where details were hardest to reproduce, particularly along the edges of the dark object and the curved strokes of the digits.

### Does patch size matter at the same compression ratio?

We adjusted K so each configuration used exactly 32,768 values, giving **8× compression**.

| Patch size | Centers | MSE | PSNR |
|---:|---:|---:|---:|
| 4 × 4 | 1,024 | 5.16 | 41.01 dB |
| 8 × 8 | 448 | 14.26 | 36.59 dB |
| 16 × 16 | 124 | 41.29 | 31.97 dB |

On this photograph, the smallest patches preserved curved strokes and diagonal edges best. Larger patches produced more visible square boundaries.

## Verification and bonus experiments

- **Reference check.** With identical starting centers at K = 64, our implementation and scikit-learn both produced a within-cluster sum of squares of 9,453,071.2644 and a PSNR of 32.56047 dB. The notebook uses scikit-learn only for this check.
- **Initialization.** Across five random seeds, PSNR varied by 0.6176 dB. Training took 34–76 iterations.
- **PCA comparison.** At an equal budget of 20,864 values (12.56× compression), K-Means with 262 centers achieved 35.48 dB and PCA with five components achieved 35.04 dB. We compute the PCA directions using power iteration and orthogonalization in NumPy.
- **Worked example.** A 16 × 16 image shows the initial centers, both K-Means updates, label maps and reconstruction errors. Hand calculations trace patch 2 from its first assignment to its final squared error. Both patch sizes use 80 stored values.
