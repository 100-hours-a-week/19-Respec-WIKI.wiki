# 스펙분석 pdf파일 ocr 모델 비교

## Pororo
한글 OCR 성능이 좋다 하여 사용해 보려 했지만   
python 3.6 / torch 1.6.0 ( cuda 10.1)  / torchivision==0.7.0 환경 필요하여 코랩상에서 테스트가 불가능   
사용하는 방법이 있으나 아직 테스트를 못해봄 사용방법이 까다로움
[사용방법 링크](https://warmbot.tistory.com/11)

## OLM

## Chunker

## tesseract



한국어 모델을 이용해 봤으나 인식률이 크게 좋지 않음

## easy
테스트 해본 모델중 인식률이 가장 좋았으며 모델의 성능을 높인다면 사용하기 좋을꺼 같다는 생각이 듦
