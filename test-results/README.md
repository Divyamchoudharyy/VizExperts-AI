# Visual Test Results

The accompanying test-results document was supplied as an eight-page, image-only PDF. It contains visual inspection examples for two views of a metal assembly.

## What the images show

- The first set of pages shows the front face of a metal box assembly with fasteners and washers. The examples include original photographs and annotated inspection views.
- Green outlines and labels mark regions identified by the inspection visualization. Red circular annotations are used to draw attention to selected fastener locations in some examples.
- The final view shows another face of the assembly, including a side-cover region and labeled M8/M10 bolt locations, with green region outlines.
- These images are qualitative examples of inspection output. The PDF does not provide a machine-readable ground-truth table, sample-level predictions, accuracy, precision, recall, or other aggregate evaluation metrics.

## Important reproducibility note

This document records visual evidence only. It is not the source dataset required to execute `main.py`.

The runnable image set still needs its original files, including:
- `Mask_00_00.bmp`
- `BG_00.png`
- The original foreground/test images
- The real JSON metadata files for the root and `TestCase2/` datasets

Do not treat this summary as a substitute for those inputs.
