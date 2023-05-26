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
---
## 소스 코드 받기
* git clone https://github.com/tesseract-ocr/tessdata_best.git : 최상의 성능 모델
* git clone https://github.com/tesseract-ocr/langdata.git : 언어 데이터
* git clone https://github.com/tesseract-ocr/tesstrain.git : 훈련 명령어

# Building the Training Tools
1. configure
    * ./configure
2. build the training tools
    * make
    * make training
    * sudo make training-install
3. ScrollView.jar (필수는 아니지만 유용함)
    * make ScrollView.jar
    * export SCROLLVIEW_PATH=$PWD/java
