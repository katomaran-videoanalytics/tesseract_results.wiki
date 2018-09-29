## MODEL USED:GOOGLE VISION 

### INPUT IMAGES

**INVERSION OF RECTANGLE IMAGE**

| ![rec12](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/rec_c2.jpg) |  ![rec13](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/inv_num2.jpg) |
|:---:|:---:|
| **IMAGE 1**  | **IMAGE 2**| 
_BEFORE INVERSION_ | _AFTER INVERSION_ | 

**INVERSION OF SQUARE IMAGE**

| ![rec12](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/sq7.jpg) |  ![rec13](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/inv_sq7.jpg) |
|:---:|:---:|
| **IMAGE 3**  | **IMAGE 4**| 
_BEFORE INVERSION_ | _AFTER INVERSION_ | 


**INPUT IMAGES URL:** https://drive.google.com/open?id=1Xr4gUxbZYHCgbOQiNOMO-peXyEtCph_D


***

### RESULTS


| ![withoutfilter](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/rec_go_invert.png) | ![filter](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/sq_go_invert.png)
|:---:|:---:|
| **TABLE 3**  | **TABLE 4**|
 _OUTPUT FOR INVERTED RECTANGLE IMAGE_  | _OUTPUT FOR INVERTED SQUARE IMAGE_


**Tab 3: COMPARISON OF GOOGLE VISION OCR (BEFORE ALIGN VS AFTER ALIGN  WITHOUT FILTER)**

These are the output obtained from **GOOGLE VISION API**.

**INPUT:**  The images are cropped manually and given as input. The number plate is cropped perfectly and straighted and given as input for Google Vision API.

**No filter is appiled**

**NOTE:** The results are **Good compared to uncropped images**.

**Tab 4:  COMPARISON OF GOOGLE VISION OCR (BEFORE ALIGN VS AFTER ALIGN WITH FILTER)**

These are the output obtained from **GOOGLE VISION API**.

**INPUT:**  The images are cropped manually and given as input. The number plate is cropped perfectly and straighted and given as input for Google Vision API.

**Gray image filter is appiled**

**NOTE:** The results are **Good**.