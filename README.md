# Analog clock time detection

Implementation of classical computer vision algorithms for edge detection and analog clock time reading, 
built from scratch using scikit-image.

## Overview

### 1. Canny Edge Detection
Custom implementation of the Canny edge detection algorithm with configurable parameters 
(sigma, low threshold, high threshold). Tested across multiple images with analysis of 
parameter effects on edge quality and noise sensitivity.

### 2. Line Segment Detection
Implementation of `get_line_segments` using the Probabilistic Hough Transform. 
Segments are validated against a given line direction (ρ, θ) using point-to-line 
distance within a configurable tolerance.

### 3. Clock Time Extraction
`extract_time` function that reads the time from analog clock images using:
- Circle detection to find the clock center
- Canny edge detection on the central region
- Hough line detection to find the two dominant hands
- Segment length comparison to distinguish hour vs minute hand

**Bonus:** Extended extract_time algorithm to handle a bonus clock type with a seconds hand, using erosion 
to isolate hands and a separate detection strategy for the sub-dial.

### Conclusion

The clock time extraction algorithm worked correctly on all 12 standard clock sequences.
The bonus extension successfully handled clocks with a seconds hand (bonus1–bonus7) using
erosion to isolate hands and sub-dial center detection for the seconds hand angle.
Adapting the algorithm to bonus8–bonus11 (different clock type) remained a challenge,
as parameter changes that improved those cases degraded performance on the first type.

