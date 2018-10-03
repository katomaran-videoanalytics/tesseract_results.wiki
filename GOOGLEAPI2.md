## MODEL USED:GOOGLE VISION 

### INPUT IMAGES

**INVERSION OF RECTANGLE IMAGE**

| ![rec12](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/t2_rec.jpg) |  ![rec13](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/t2_invrec.jpg) |
|:---:|:---:|
| **IMAGE 1**  | **IMAGE 2**| 
_BEFORE INVERSION_ | _AFTER INVERSION_ | 

**INVERSION OF SQUARE IMAGE**

| ![rec12](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/t2_squ.jpg) |  ![rec13](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/t2_invsqu.jpg) |
|:---:|:---:|
| **IMAGE 3**  | **IMAGE 4**| 
_BEFORE INVERSION_ | _AFTER INVERSION_ | 


**INPUT IMAGES URL:** https://drive.google.com/open?id=1ImiVq5JU7TT2ssNf8InjtdbTFrntXqcA

* Results for **Rectangle number plate** using **GOOGLE API** without color inversion is discussed [here](https://github.com/katomaran-videoanalytics/tesseract_results/wiki/GOOGLE_FOR_RECTANGLE).

* Results for **Square number plate** using **GOOGLE API** without color inversion is discussed [here](https://github.com/katomaran-videoanalytics/tesseract_results/wiki/GOOGLE_FOR_SQUARE).


***

### RESULTS


| ![withoutfilter](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/t2_google_invrec.png) | ![filter](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/t2_google_invsqu.png)
|:---:|:---:|
| **TABLE 1**  | **TABLE 2**|
 _OUTPUT FOR INVERTED RECTANGLE IMAGE_  | _OUTPUT FOR INVERTED SQUARE IMAGE_


**Tab 1: RESULTS FOR INVERTED RECTANGLE IMAGE**

* These are the output obtained from **GOOGLE VISION API**.

* **INPUT:**  The images are cropped manually and the image is **color inverted** and given as input. The number plate is cropped perfectly and straighted and given as input for Google Vision API.


* **NOTE:** The results are **GOOD**.

**Tab 2: RESULTS FOR INVERTED SQUARE IMAGE**

* These are the output obtained from **GOOGLE VISION API**.

* **INPUT:**  The images are cropped manually and the image is **color inverted** and given as input. The number plate is cropped perfectly and straighted and given as input for Google Vision API.


* **NOTE:** The results are **BETTER**.
