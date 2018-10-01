# BASIC INFORMATION

**MODEL USED:** TESSERACT OCR

**VERSION:** 4.0 BETA

**SYSTEM USED:** UBUNTU 16.04

## TESTING WITH SQUARE SHAPED NUMBER PLATE


### INPUT IMAGES

| ![rec12](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/num11.jpg) |  ![rec13](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/squ_c.jpg) |![rec12](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/squ_g.jpg) |
|:---:|:---:|:---:|
| **IMAGE 1**  | **IMAGE 2**| **IMAGE 3** |
_UNCROPPED IMAGES_ | _CROPPED IMAGES_ | GRAY_SCALED IMAGES |

**INPUT IMAGES URL:** https://drive.google.com/open?id=1Xr4gUxbZYHCgbOQiNOMO-peXyEtCph_D


***

### RESULTS

| ![withoutfilter](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/sq_uncrop12.png) | ![filter](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/sq_uncrop13.png)
|:---:|:---:|
| **TABLE 1**  | **TABLE 2**|
**_SQUARE UNCROPPED IMAGE WITH PSM 12_**  | **_SQUARE UNCROPPED IMAGE WITH PSM 13_**


**Tab 1:** These are the output obtained from **tesseract 4.0.**

 * **INPUT:**  The images are **uncropped** and given as input.

 *  Configuration of this tesseract is **config=('-l eng --oem 3 --psm 12')**

 * **NOTE:** The results are **not satisfied**.

**Tab 2:** These are the output obtained from **tesseract 4.0.**

* **INPUT:**  The images are **uncropped** and given as input.

* Configuration of this tesseract is **config=('-l eng --oem 3 --psm 13')**

* **NOTE:** The results are **not satisfied**.

| ![withoutfilter](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/sq_psm12.png) | ![filter](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/sq_psm13.png)
|:---:|:---:|
| **TABLE 3**  | **TABLE 4**|
**_SQUARE CROPPED IMAGE WITH PSM 12_**  |**_SQUARE CROPPED IMAGE WITH PSM 13_**


**Tab 3:** These are the output obtained from **tesseract 4.0**.

* **INPUT:**  The images are **cropped** manually and given as input. The number plate is cropped perfectly and straighted and given as input for tesseract.

* Configuration of this tesseract is **config=('-l eng --oem 3 --psm 12')**

* **NOTE:** The results are **not satisfied.**

**Tab 4:** These are the output obtained from **tesseract 4.0.**

* **INPUT:**  The images are **cropped** manually and given as input. The number plate is cropped perfectly and straighted and given as input for tesseract.

* Configuration of this tesseract is **config=('-l eng --oem 3 --psm 13')**

* **NOTE:** The results are **not satisfied**.  

| ![withoutfilter](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/sq_gray_psm12.png) | ![filter](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/sq_gray_psm13.png)
|:---:|:---:|
| **TABLE 5**  | **TABLE 6**|
**_GRAY SQUARE CROPPED IMAGE WITH PSM 12_**  |**_GRAY SQUARE CROPPED IMAGE WITH PSM 13_**

**Tab 5:** These are the output obtained from **tesseract 4.0**.

* **INPUT:**  The images are **cropped** manually and given as input. The number plate is cropped perfectly and straighted and given as input for tesseract. Gray_scale filter is applied and given as input.

* Configuration of this tesseract is **config=('-l eng --oem 3 --psm 12')**

* **NOTE:** The results are **not satisfied**.

**Tab 6:** These are the output obtained from **tesseract 4.0.**

* **INPUT:**  The images are **cropped** manually and given as input. The number plate is cropped perfectly and straighted and given as input for tesseract. Gray_scale filter is applied and given as input.

* Configuration of this tesseract is **config=('-l eng --oem 3 --psm 13')**

* **NOTE:** The results are **not satisfied.**      
