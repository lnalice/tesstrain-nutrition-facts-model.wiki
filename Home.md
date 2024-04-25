# Welcome to my tesstrain-nutrition-facts-model Wiki

__This page is written by Nayoung Lee (lnalice) to explain what I did with the tesseract model.__
* __I trained the model specifically for reading nutrition labels.__
* I used __Pharmaceutical and cosmetic packaging data from AI-Hub__.
* All code was done in __Bash__.
<br>
<br>


# Training Tesseract with tesstrain (fine-tuning method)
- I referred to the [_official documentation of tesstrain_](https://tesseract-ocr.github.io/tessdoc/tess3/Training-Tesseract-%E2%80%93-tesstrain.sh.html).
<br>

## Library Installation
1. __Additional Considerations__
    * `sudo vi /etc/apt/sources.list` : Check the Ubuntu version (I am using Jammy).
    * `sudo apt update` : If you encounter 404 NOT FOUND, run this command once in between.
2. __Mandatory Installations__
    * `sudo apt install libtool autoconf automake`
    * `sudo apt install curl`
    * `sudo apt install pkg-config`
    * `sudo apt install libpng-dev libjpeg8-dev libtiff5-dev`
    * `sudo apt install libwebpdemux2 libwebp-dev libopenjp2-7-dev libgif-dev libcurl4-openssl-dev`
3. __Tesseract Installation__
    * `sudo apt install tesseract-ocr` : install tesseract
4. __Training Tools Installation__
    * `sudo apt install libicu-dev libpango1.0-dev libcairo2-dev` : install training tools
5. __Developer Tools Installation__
    * `sudo apt install libtesseract-dev` : install developer tools

<br>

## Obtaining the Source Code
* `git clone https://github.com/tesseract-ocr/tessdata_best.git` : Best performance model
* `git clone https://github.com/tesseract-ocr/langdata.git` : Language data
* `git clone https://github.com/tesseract-ocr/tesstrain.git` : Training commands

<br>


## Building the Training Tools
1. __Configure__
    * `./configure`
2. __Build the training tools__
    * `make`
    * `make training`
    * `sudo make training-install`
3. __ScrollView.jar (optional but useful)__
    * `make ScrollView.jar`
    * `export SCROLLVIEW_PATH=$PWD/java`

<br>
<br>


## Data Preprocessing
__I trained and tested using the AIHub dataset, and data preprocessing was performed in bash.__
<br>

__Here is the data set I used [_Pharmaceutical and cosmetic packaging OCR data from AI-Hub_](https://aihub.or.kr/aihubdata/data/view.do?currMenu=&topMenu=&aihubDataSe=data&dataSetSn=633)__
1. __Download Necessary Data__
    * Cosmetics container images from AIHub - Used for product information sample data.
    * Source data: in the format of medicine_00000.jpg or medicine_00000.jpeg.
    * Labeling data: in the format of medicine_00000.json.
    * Stored both types of data in medicine_image and medicine_label folders, respectively.
2. __Desired Data Format__
    * Source data: medicine_00000.png
    * Labeling data: medicine_00000.gt.txt (Extract only the text category from the original labeling data)
3. __Data preprocessing into the desired format (bash shell)__
    * ```bash
      for i in medicine_*.json; do grep -o '"text": "[^"]*' $i | grep -o '[^"]*$' | tr '\n' ' ' > ../fin_label/${i%.json}.gt.txt; done
      ```
    * `cp -r ../../../med_data/fin_label/* .`
    * `cp -r ../../../med_data/med_image/* .`
    * ```bash
      for i in *.jpg; do mv $i ${i%.jpg}.png; done
      ```
    * ```bash
      for i in *.jpeg; do mv $i ${i%.jpeg}.png; done
      ```
4. __Final training data (stored in med_data folder)__
    * __med_image__: medicine_00001.png ~medicine_00651.png
    * __fin_label__: medicine_00001.gt.txt ~ medicine_00651.gt.txt

<br>



## Setting for Training Model
1. __Language data__: tesstrain/data/langdata
    * `mv langData/Hangul.unicharset langdata/Common.unicharset langdata/Latin.unicharset langdata/radical-stroke.txt .`
2. __Training data__: tesstrain/data/nutrition-facts-model-ground-truth
    * `cp -r med_data/med_image/ tesstrain/data/nutrition-facts-model-ground-truth/`
    * `cp -r med_data/fin_label/ tesstrain/data/nutrition-facts-model-ground-truth/`
3. __Additional Installation and Configuration (within tesstrain folder)__
    * `pip install -r requirements.txt`
    * `export PATH=”/home/bob/.local/bin:$PATH”`

<br>



## Training Model
* `make training MODEL_NAME=nutrition-facts-model`
* `make training MODEL_NAME=nutrition-facts-model START_MODEL="kor" TESSDATA=../tessdata_best DATA_DIR=./data GROUND_TRUTH_DIR=./data/nutrition-facts-model-ground-truth`

<br>

## Example of Warning Messages
1. __Warning: Invalid resolution 0 dpi. Using 70 instead__
    * When using Tesseract OCR to process PNG files, Tesseract uses the pixel count and pixel density of the image to recognize it, even though the image file itself does not contain resolution information.
2. __Failed to load list of training filenames from ./data/nutrition-facts-model/list.train__
    * ```bash
      for i in {00001..00651}; do echo "./data/nutrition-facts-model-ground-truth/medicine_$i.png ./data/nutrition-facts-model-ground-truth/medicine_$i.gt.txt" >> ./data/nutrition-facts-model/list.train; done
      ```
    * Add to list.train

<br>
<br>
