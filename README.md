# Image_Processing_PCB

## Introduction
Image processing and machine vision project for robot with an application to evaluate the width of soldier joints on PCB circuits

## Technologies
- Python
- OpenCV
- Numpy
- Tifffile
- Skimage

## How to run all the project

```bash
python main.py

```

## Result

### Input PCB
![Input](result/input.png)

### Matching
![Match](result/align_match.jpg)

### Alignment
![Align](result/alignment.jpg.jpg)

- Difference Map: Difference between Reference image and Target image after alignment 
- Strict Thresh: Thresholding use Binary(x, y)
- Clean silk mask: Mask silkscreen use morphological operation(Eroson - remove little interference pixel; Dilation - Restore object; Opening)
- Final detection: Detected object

### Final result
<p result="center">
  <img src="result/final.png" width="40%"/>
  <img src="result/final1.png" width="40%"/>
</p>
