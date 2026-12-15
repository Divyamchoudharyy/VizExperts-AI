# Architecture Notes

This document outlines a possible extension of the current part-presence inspection script toward location and size verification. The current `main.py` implementation performs pixel-level presence classification only; the measurement capabilities described here are not implemented.

## Current implementation

The application reads part metadata from JSON, maps each `StencilValue` to a region in the labeled mask, and compares the region in a test image with the reference background. When test images are unavailable, it uses edge strength around the mask boundary. It then generates annotated images showing present and absent regions.

## Possible future direction

A more advanced inspection workflow could separate the process into the following stages:

1. **Input and calibration:** load reference and test images, validate dimensions, and apply camera calibration where available.
2. **Part-region extraction:** read part metadata and identify each part's mask region.
3. **Image registration:** align the test image with the reference coordinate system before comparing regions.
4. **Presence verification:** evaluate the aligned region using suitable appearance or feature-based checks.
5. **Location and size measurement:** estimate part position and dimensions in calibrated image coordinates.
6. **Tolerance evaluation:** compare measured values against configured engineering tolerances.
7. **Reporting:** produce annotated images and structured inspection results.

These are architectural recommendations for future development, not claims about existing functionality.
