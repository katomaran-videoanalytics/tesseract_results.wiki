## MODEL USED: TESSERACT 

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

* Results for **Rectangle number plate** using tessearct without color inversion is discussed [here](https://github.com/katomaran-videoanalytics/tesseract_results/wiki/TESSERACT_FOR_RECTANGLE).

* Results for **Square number plate** using tessearct without color inversion is discussed [here](https://github.com/katomaran-videoanalytics/tesseract_results/wiki/TESSERACT_FOR_SQUARE).


***

### RESULTS


| ![withoutfilter](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/t_inv_rectpsm12.png) | ![filter](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/t_invsq_psm11.png)| ![filter](https://github.com/katomaran-videoanalytics/tesseract_results/blob/master/t_invsq_psm12.png) 
|:---:|:---:|:---:|
| **TABLE 1**  | **TABLE 2**|**TABLE 3**|
 _OUTPUT FOR INVERTED RECTANGLE IMAGE (**PSM12**)_  | _OUTPUT FOR INVERTED SQUARE IMAGE (**PSM11**)_| _OUTPUT FOR INVERTED SQUARE IMAGE (**PSM12**)_


**Tab 1: RESULTS FOR INVERTED RECTANGLE IMAGE WITH PSM 12**

* These are the output obtained from **TESSERACT**.

* **INPUT:**  The images are cropped manually and the image is **color inverted** and given as input. The number plate is cropped perfectly and straighted and given as input for Tesseract.

* Configuration of this tesseract is **config=('-l eng --oem 3 --psm 12')**

* **NOTE:** The results are **BETTER** compared to previous tesseract ouputs.

**Tab 2: RESULTS FOR INVERTED SQUARE IMAGE WITH PSM11**

* These are the output obtained from **TESSERACT**.

* **INPUT:**  The images are cropped manually and the image is **color inverted** and given as input. The number plate is cropped perfectly and straighted and given as input for Tesseract.


* Configuration of this tesseract is **config=('-l eng --oem 3 --psm 11')**


* **NOTE:** The results are **NOT SATISFIED**.


**Tab 3: RESULTS FOR INVERTED SQUARE IMAGE WITH PSM12**

* These are the output obtained from **TESSERACT**.

* **INPUT:**  The images are cropped manually and the image is **color inverted** and given as input. The number plate is cropped perfectly and straighted and given as input for Tesseract.

* Configuration of this tesseract is **config=('-l eng --oem 3 --psm 12')**

* **NOTE:** The results are **NOT SATISFIED**.

