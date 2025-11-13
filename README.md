# Number Plate Detection Using DIP

This repository contains a Google Colab-ready notebook that demonstrates a classical digital image processing pipeline for detecting and segmenting license plates from vehicle images.

## Features
- Grayscale conversion, bilateral filtering, and Canny edge detection to highlight potential plate regions.
- Contour analysis with shape and aspect-ratio filtering to isolate the license plate.
- Adaptive thresholding and morphological operations to enhance the cropped plate.
- Character segmentation heuristics to outline probable alphanumeric glyphs.

## Requirements
- Python 3 (tested in Google Colab environment)
- OpenCV
- NumPy
- Matplotlib

All dependencies are pre-installed in Google Colab. For local execution, install them via:

```
pip install opencv-python numpy matplotlib
```

## Getting Started
1. Launch `Number plate detection using dip.ipynb` in Google Colab (recommended) or another Jupyter environment with the listed dependencies.
2. Execute the cells sequentially. When prompted, upload a vehicle image containing a license plate.
3. Review the plotted outputs to inspect plate detection, extraction, and character segmentation results.

## Project Structure
- `Number plate detection using dip.ipynb` — main notebook implementing the detection pipeline.

## Notes
- The notebook focuses on deterministic image-processing techniques; it does not perform optical character recognition (OCR).
- Character detection quality depends on image clarity, plate orientation, and lighting conditions. Fine-tune thresholds or morphological parameters if needed.


