# BASIC INFORMATION

**MODEL USED:** TESSERACT OCR

**VERSION:** 4.0 BETA

**SYSTEM USED:** UBUNTU 16.04

## TESTING WITH RECTANGLE SHAPED NUMBER PLATE

### INPUT IMAGES

| ![rec12](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/num1.jpg) |  ![rec13](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/rec_c1.jpg) |![rec12](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/rec_g1.jpg) |
|:---:|:---:|:---:|
| **IMAGE 1**  | **IMAGE 2**| **IMAGE 3** |
_UNCROPPED IMAGES_ | _CROPPED IMAGES_ | GRAY_SCALED IMAGES |

**INPUT IMAGES URL:** https://drive.google.com/open?id=1Xr4gUxbZYHCgbOQiNOMO-peXyEtCph_D


***


### RESULTS

| ![rec12](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/cropped_result.png) |  ![rec13](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/cropped-psm13.png)
|:---:|:---:|
| **TABLE 1**  | **TABLE 2**|
_(tessaract with config=('-l eng --oem 3 --psm 12') )_ | _(tessaract with config=('-l eng --oem 3 --psm 13') )_

**Tab 1:** These are the output obtained from **tesseract 4.0.**

* **INPUT:**  The images are cropped manually and given as input. The number plate is cropped perfectly and straighted and given as input for tesseract.

* Configuration of this tesseract is **config=('-l eng --oem 3 --psm 12')**

* **NOTE:** The results are **not satisfied**.

**Tab 2:** These are the output obtained from **tesseract 4.0.**

* **INPUT:**  The images are cropped manually and given as input. The number plate is cropped perfectly and straighted and given as input for tesseract.

* Configuration of this tesseract is **config=('-l eng --oem 3 --psm 13')**

* **NOTE:** The results are **not satisfied**.
