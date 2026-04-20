# Burn Image Creation Pipeline

A Python-based image processing pipeline for generating burn-in test images for MR display hardware evaluation.

## Overview

This project processes multiple source images (BMP) through a series of pipelines to create optimized burn-in test images. The pipeline includes pixel averaging, normalization, scaling, and randomized pixel shifting with various edge-handling strategies (blending, mirror padding).

## Project Structure

```
20260226_Burn_Image_Creation2/
├── main.py                    # Main orchestrator - runs all pipelines sequentially
├── show_histogram.py          # RGB histogram visualization tool
├── create_histogram_ppt.py    # PowerPoint report generator for histogram analysis
├── requirements.txt           # Python dependencies
├── input/                     # Source BMP images (Oona EE Workbook & Game screens)
├── output/                    # Generated output images and reports
├── src/                       # Individual pipeline modules
│   ├── 01_mean_image.py       # Create uniform color images from mean pixel values
│   ├── 02_normalize_image.py  # Normalize images to 0-255 range
│   ├── 03_averaged_image.py   # Pixel-wise image averaging
│   ├── 04_scale_image.py      # Scale image dynamic range
│   ├── 05_random_shift_image.py   # Random pixel shift
│   ├── 06_shift_mirror_image.py   # Random shift with mirror padding
│   ├── 07_shift_millions.py       # Million-scale random shift (vectorized)
│   ├── 08_create_ppt.py           # PowerPoint generation
│   ├── 09_combined_mean_image.py  # Combined mean image processing
│   └── 10_shift_averaged_image.py # Shift averaged image
├── config/                    # Configuration files
├── data/                      # Data files
├── docs/                      # Documentation
└── tests/                     # Test files
```

## Pipelines

| # | Pipeline | Description |
|---|----------|-------------|
| 1 | **Mean Image** | Creates uniform color images using per-channel mean pixel values |
| 2 | **Normalize** | Normalizes images to full 0-255 dynamic range |
| 3 | **Averaged Image** | Pixel-wise averaging across all input images |
| 4 | **Scale Averaged** | Scales the averaged image to 0-255 range |
| 5 | **Random Shift (Blend)** | Applies random pixel shifts with edge blending |
| 6 | **Random Shift (Mirror)** | Applies random pixel shifts with mirror padding |
| 7 | **Million-Scale Shift** | 5M iterations of vectorized random shifts with mirror padding |
| 8 | **Create PPT** | Generates PowerPoint documentation of the pipeline |

## Setup

```bash
pip install numpy pillow matplotlib python-pptx
```

## Usage

Run the full pipeline:

```bash
python main.py
```

Generate histogram analysis for output images:

```bash
python show_histogram.py
```

Create histogram analysis PowerPoint report:

```bash
python create_histogram_ppt.py
```

## Input Images

- **Oona EE Workbook Text** (1-5): Text-based screen captures for burn-in testing
- **Oona Game** (1-5): Game screen captures for burn-in testing

## Output

- `averaged_image.bmp` - Pixel-wise averaged image from all inputs
- `averaged_image_scaled.bmp` - Scaled to full 0-255 range
- `Final_averaged_image_millions_shift.bmp` - After 5M random shifts
- `Final_averaged_image_millions_shift_scaled_255.bmp` - Final scaled output
- Histogram PNG files for visual analysis
- PowerPoint reports

## Author

**Byung Geun Jun** — MR Display Hardware Team
