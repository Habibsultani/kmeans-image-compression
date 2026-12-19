# K-Means Image Compression

How much of a photograph can we reconstruct from just 64 small image patches? In this [Jupyter notebook](Habib_Sultani_22061001.ipynb), we implement K-Means from scratch in NumPy and use it to compress a grayscale photograph. With 64 learned patterns, both handwritten numbers remained readable at **35.33 dB PSNR** while the representation used **32× fewer numerical values**.

Developed by Habib Sultani and Arman Ali for **BİL429 — Makine Öğrenmesi** at Ondokuz Mayıs University. The notebook explanations are in Turkish.

## Run the notebook

Keep `image.jpeg` beside the notebook. From the repository root, create a virtual environment and start JupyterLab.

```bash
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS and Linux. Then run

```bash
python -m pip install numpy matplotlib pillow scikit-learn ipykernel jupyterlab
python -m jupyterlab
```

Open `Habib_Sultani_22061001.ipynb`, select the environment's Python kernel, and choose **Restart Kernel and Run All Cells**. The saved outputs also let you inspect the results without running the notebook.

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
| 4 | 4,352 | 60.24× | 89.71 | 28.60 dB |
| 16 | 5,120 | 51.20× | 37.03 | 32.45 dB |
| **64** | **8,192** | **32.00×** | **19.06** | **35.33 dB** |
| 256 | 20,480 | 12.80× | 11.84 | 37.40 dB |

We selected **K = 64** because it was the smallest tested setting that preserved both handwritten numbers. The error map shows where details were hardest to reproduce, particularly along the cable, barcode and diagonal edges.

### Does patch size matter at the same compression ratio?

We adjusted K so each configuration used exactly 32,768 values, giving **8× compression**.

| Patch size | Centers | MSE | PSNR |
|---:|---:|---:|---:|
| 4 × 4 | 1,024 | 3.16 | 43.14 dB |
| 8 × 8 | 448 | 9.49 | 38.36 dB |
| 16 × 16 | 124 | 29.49 | 33.43 dB |

On this photograph, the smallest patches preserved curved strokes and diagonal edges best. Larger patches produced more visible square boundaries.

## Verification and bonus experiments

- **Reference check.** With identical starting centers at K = 64, our implementation and scikit-learn both produced a within-cluster sum of squares of 4,995,852.0263 and a PSNR of 35.33011 dB. The notebook uses scikit-learn only for this check.
- **Initialization.** Across five random seeds, PSNR varied by 0.4804 dB. Training took 43–100 iterations, with seed 0 reaching the 100-iteration limit.
- **PCA comparison.** Five principal components achieved 37.85 dB at 12.56× compression. K-Means with 256 centers achieved 37.40 dB at 12.80×.
- **Worked example.** A 16 × 16 image demonstrates patch extraction, training, encoding, decoding and error measurement with numbers small enough to inspect by hand.
