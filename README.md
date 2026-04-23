🧪 Fluorescent Cell Particle Counting using ImageJ 

📌 Objective
The objective of this assignment is to perform automated particle (cell) counting and basic measurement analysis on a fluorescent microscopy image using image processing techniques in Fiji (ImageJ).

🧰 Software Used
- Fiji (ImageJ distribution)
- CSV for data export
- GitHub for submission

🧫 Sample Description
The selected sample is a fluorescent microscopy image of cells, where cells appear as bright objects against a dark background. This type of image is suitable for automated detection and counting using thresholding techniques.

⚙️ Methodology
1. Image Preparation
- Opened the image in Fiji
- Converted image to grayscale using:
  "Image → Type → 8-bit"
2. Background Subtraction
- Removed uneven illumination using:
  "Process → Subtract Background"
- Rolling ball radius adjusted (~12–50 pixels)
3. Contrast Enhancement
- Adjusted brightness and contrast:
  "Image → Adjust → Brightness/Contrast → Auto
4. Thresholding
- Applied threshold:
  "Image → Adjust → Threshold"
- Adjusted sliders to highlight cells clearly without losing data
- Applied threshold to convert into binary image
5. Binary Processing
- Filled holes inside detected cells:
  "Process → Binary → Fill Holes"
- Converted to mask:
  "Process → Binary → Convert to Mask"
- Separated overlapping cells:
  "Process → Binary → Watershed"
6. Measurement Settings
- Selected parameters using:
  "Analyze → Set Measurements"
- Parameters included:
  - Area
  - Perimeter
  - Circularity
  - Mean Intensity
7. Particle Analysis
- Performed automated counting:
  "Analyze → Analyze Particles"
- Parameters used:
  - Size: 50 – Infinity pixels
  - Circularity: 0.3 – 1.0
- Options enabled:
  - Display Results
  - Summarize
  - Exclude on Edges
📊 Results

- Total number of cells detected: [11]
- Measurements obtained for each detected cell include:
  - Area
  - Shape descriptors
  - Intensity values
- Results exported as a CSV file
- 
💾 Output Files
The following files are included in this repository:
- Original microscopy image
- Processed (thresholded & labeled) image
- Results data file (.csv)

📷 Observations

- Fluorescent cells were successfully distinguished from background
- Thresholding allowed clear segmentation of cells
- Watershed helped separate overlapping cells
- Some small noise particles were excluded using size filtering

⚠️ Limitations

- Threshold selection may affect accuracy
- Overlapping cells may not be perfectly separated
- Noise in image can affect particle detection

✅ Conclusion

Automated particle counting using Fiji is an effective method for analyzing fluorescent microscopy images. It provides accurate cell counts and quantitative measurements when proper preprocessing and parameter tuning are applied.

📚 References
- ImageJ/Fiji official documentation
- Basic image processing protocols for microscopy analysis
