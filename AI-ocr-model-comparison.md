# 스펙분석 pdf파일 ocr 모델 비교

   
![이미지](https://github.com/100-hours-a-week/19-Respec-WIKI/blob/main/1.jpg)

## Pororo
한글 OCR 성능이 좋다 하여 사용해 보려 했지만   
python 3.6 / torch 1.6.0 ( cuda 10.1)  / torchivision==0.7.0 환경 필요하여 코랩상에서 테스트가 불가능   
사용하는 방법이 있으나 아직 테스트를 못해봄 사용방법이 까다로움   
[사용방법 링크](https://warmbot.tistory.com/11)

## easy OCR
![이미지](https://github.com/100-hours-a-week/19-Respec-WIKI/blob/main/easy%20OCR.png)   
- 한국어 부분에 박스가 잘 매칭되어 있는것을 확인할수 있다
![이미지](https://github.com/100-hours-a-week/19-Respec-WIKI/blob/main/easy%20OCR_%20recognize.png)

## tesseract

![이미지](https://github.com/100-hours-a-week/19-Respec-WIKI/blob/main/Tesseract%20OCR.png)
- 한국어가 아닌 부분에 박스가 있으며 생각보다 좋지 않은 인식률을 보인다
![이미지](https://github.com/100-hours-a-week/19-Respec-WIKI/blob/main/Tesseract%20OCR_recognize.png)

