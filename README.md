# VizExperts-AI

Computer vision-based assembly part presence inspection using Python, OpenCV, and NumPy.

This project checks whether parts represented in a CAD-derived stencil mask appear in assembly images. It classifies each part as present or absent and generates annotated images for review.

## How it works

1. Loads part names and stencil pixel values from a JSON metadata file.
2. Reads `Mask_00_00.bmp`, where each part is represented by its `StencilValue`, and loads `BG_00.png` as the reference background.
3. Selects each matching mask region and slightly erodes its edges to reduce boundary noise.
4. Checks each test image:
   - If `*TestImage*.png` files exist, compares pixels inside each part region with `BG_00.png`. A mean color difference below `10` is treated as present.
   - If no test images exist, treats `BG_00.png` as the inspected image and checks edge strength around each part boundary. A mean gradient above `17` is treated as present.
5. Writes annotated images: present regions are green and absent regions are red, with part labels.

The thresholds are fixed in `main.py` and may need adjustment for different cameras, lighting, or image sets. This is a pixel-level presence check; it does not align images, measure part dimensions, or verify millimeter tolerances.

## Project structure

- `main.py` — inspection logic and output generation.
- `0000.json` — part metadata for the root image set.
- `Mask_00_00.bmp` — labeled part mask for the root image set.
- `BG_00.png` — reference background for the root image set.
- `BG_00_TestImage*.png` — optional test images compared with the reference.
- `FG_00.png` — foreground image for the root image set.
- `TestCase2/` — second image set with its own metadata, mask, and images.
- `architecture.md` — outline for a more advanced location and size verification system; those measurement features are not implemented by `main.py`.
- `requirements.txt` — Python dependencies.

## Requirements

- Python 3.9 or newer
- OpenCV (`opencv-python`)
- NumPy

## Setup and run

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\\Scripts\\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies and run:

```bash
python -m pip install -r requirements.txt
python main.py
```

Run `python main.py` from the project root. The script processes the root folder and, if present, `TestCase2/`.

## Outputs

Generated results are written under `outputs/`:

- Root test images: `outputs/<test-image-name>/present_parts.png` and `absent_parts.png`.
- `TestCase2` images: `outputs/TestCase2/<test-image-name>/present_parts.png` and `absent_parts.png`.
- If a folder has no `*TestImage*.png`, results are written directly into its output folder.

The console prints each part's classification and the score used.
