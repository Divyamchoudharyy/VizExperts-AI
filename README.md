# VizExperts-AI

Computer vision-based assembly part presence inspection using Python, OpenCV, and NumPy.

This project checks whether parts represented by labeled mask regions appear in assembly images. It classifies each part as present or absent and generates annotated images for review.

## How it works

1. Loads part names and stencil pixel values from JSON metadata.
2. Reads a labeled mask image and a reference background image.
3. Extracts each part region from the mask.
4. Checks each test image by comparing the pixels in each part region with the reference background. If test images are unavailable, the script uses edge strength around the part boundary.
5. Writes annotated images, using green for present regions and red for absent regions.

The thresholds are fixed in `main.py` and may need adjustment for different cameras, lighting, or image sets. This is a pixel-level presence check; it does not align images, measure part dimensions, or verify engineering tolerances.

## Project structure

- `main.py` — inspection logic and output generation.
- `architecture.md` — outline for a more advanced location and size verification system; those measurement features are not implemented by `main.py`.
- `requirements.txt` — Python dependencies.
- `test-results/README.md` — summary of the supplied visual inspection examples.

## Dataset status

**The original sample dataset is not yet included in this repository.** The visual test-results PDF supplied separately shows annotated assembly images, but it is not a replacement for the source inputs needed to run the script.

To run the project, add the original files using the folder layout expected by `main.py`, including:
- The JSON part metadata file(s).
- `Mask_00_00.bmp` labeled mask.
- `BG_00.png` reference image.
- The original foreground and test images.
- The corresponding files for `TestCase2/`, if that dataset is to be processed.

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

Run `python main.py` from the project root. The script expects the dataset files described above. The script processes the root folder and, if present, `TestCase2/`.

## Outputs

Generated results are written under `outputs/`:

- Root test images: `outputs/<test-image-name>/present_parts.png` and `absent_parts.png`.
- `TestCase2` images: `outputs/TestCase2/<test-image-name>/present_parts.png` and `absent_parts.png`.
- If a folder has no `*TestImage*.png`, results are written directly into its output folder.

The console prints each part's classification and the score used.
