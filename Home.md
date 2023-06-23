Welcome to the tesstrain-nutrition-facts-model wiki!

# tesstrain을 이용해서 tesseract 훈련하기 (미세조정방식)
- tesstrain의 공식문서를 참고했다.
----
## 라이브러리 설치 
1. 추가 고려사항 
    * sudo vi /etc/apt/sources.list : ubuntu 버전 확인 (나는 Jammy이다)
    * sudo apt update : 404 NOT FOUND가 뜬다면, 중간에 한 번 실행한다
2. 필수 설치
    * sudo apt install libtool autoconf automake 
    * sudo apt install curl 
    * sudo apt install pkg-config
    * sudo apt install libpng-dev libjpeg8-dev libtiff5-dev
    * sudo apt install libwebpdemux2 libwebp-dev libopenjp2-7-dev libgif-dev libcurl4-openssl-dev
3. tesseract 설치
    * sudo apt install tesseract-ocr : install tesseract 
4. training tools 설치
    * sudo apt install libicu-dev libpango1.0-dev libcairo2-dev  : install training tools
5. developer tools 설치
    * sudo apt install libtesseract-dev : install developer tools

## 소스 코드 받기
* git clone https://github.com/tesseract-ocr/tessdata_best.git : 최상의 성능 모델
* git clone https://github.com/tesseract-ocr/langdata.git : 언어 데이터
* git clone https://github.com/tesseract-ocr/tesstrain.git : 훈련 명령어

---
## Building the Training Tools
1. configure
    * ./configure
2. build the training tools
    * make
    * make training
    * sudo make training-install
3. ScrollView.jar (필수는 아니지만 유용함)
    * make ScrollView.jar
    * export SCROLLVIEW_PATH=$PWD/java

---
## Data Preprocessing
1. 필요한 데이터 다운로드
    * aihub의 화장품 용기 이미지 - 제품 정보 샘플 데이터를 이용하였다.
    * 원천데이터 : medicine_00000.jpg 혹은 medicine_00000.jpeg형식을 가진다.
    * 라벨링데이터 : medicine_00000.json 형식을 가진다.
    * 두 타입의 데이터를 medicine_image, medicine_label 폴더 각각에 저장하였다.
2. 목표 데이터 형식
    * 원천데이터 : medicine_00000.png
    * 라벨링데이터 : medicine_00000.gt.txt (원본 라벨링데이터에서 text 카테고리만 추출)
3. 모델이 원하는 형식으로 데이터 전처리(bash shell)
    * for i in medicine_*.json; do grep -o '"text": "[^"]*' $i | grep -o '[^"]*$' | tr '\n' ' ' > ../fin_label/${i%.json}.gt.txt; done
    * cp -r ../../../med_data/fin_label/* .
    * cp -r ../../../med_data/med_image/* .
    * for i in *.jpg; do mv $i ${i%.jpg}.png; done
    * for i in *.jpeg; do mv $i ${i%.jpeg}.png; done
4. 최종 학습 데이터 (med_data폴더에 저장)
    * med_image : medicine_00001.png ~medicine_00651.png
    * fin_label : medicine_00001.gt.txt ~ medicine_00651.gt.txt

---
## Setting for Training Model
1. 언어데이터 : tesstrain/data/langdata
    * mv langData/Hangul.unicharset langdata/Common.unicharset langdata/Latin.unicharset langdata/radical-stroke.txt .
2. 훈련데이터 : tesstrain/data/nutrition-facts-model-ground-truth
    * cp -r med_data/med_image/ tesstrain/data/nutrition-facts-model-ground-truth/
    * cp -r med_data/fin_label/ tesstrain/data/nutrition-facts-model-ground-truth/
2. 추가 설치 및 설정 (tesstrain 폴더에서)
    * pip install -r requirements.txt
    * export PATH=”/home/bob/.local/bin:$PATH”

----
## Training Model
* make training MODEL_NAME=nutrition-facts-model
* make training MODEL_NAME=nutrition-facts-model START_MODEL="kor" TESSDATA=../tessdata_best DATA_DIR=./data GROUND_TRUTH_DIR=./data/nutrition-facts-model-ground-truth


## Warning message
1.  Warning: Invalid resolution 0 dpi. Using 70 instead
    * Tesseract OCR을 사용하여 PNG 파일을 처리할 때, 이미지 파일 자체에는 해상도 정보를 설정할 수 없지만,  Tesseract는 이미지의 픽셀 수와 픽셀 밀도를 이용하여 이미지를 인식하기 때문이다.
2. Failed to load list of training filenames from ./data/nutrition-facts-model/list.train
    * for i in {00001..00651}; do echo "./data/nutrition-facts-model-ground-truth/medicine_$i.png    ./data/nutrition-fac
ts-model-ground-truth/medicine_$i.gt.txt" >> ./data/nutrition-facts-model/list.train; done
    *  list.train 추가





