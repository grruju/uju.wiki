## Tesseract OCR 이란?
테서랙트(Tesseract)는 Apache 2.0 라이선스에 따라 사용할 수 있는 오픈 소스 텍스트 인식 (Open Source OCR) 엔진 입니다. Tesseract는 유니코드 (UTF-8)를 지원 하며 100개 이상의 언어를 지원합니다.  사용시 단점으로 GPU지원을 하지 않으며, 속도가 느린편입니다. 테서랙트 OCR 사용시 유의사항은 본문 아래쪽 내용을 참고하세요.
[https://github.com/tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract)

## 파이썬 테서랙트란?
Python-tesseract는 Google의 Tesseract-OCR Engine을 래핑한 라이브러리입니다. jpeg, png, gif, bmp, tiff 등을 포함하여 Pillow 및 Leptonica 이미징 라이브러리에서 지원하는 모든 이미지 유형을 읽을 수 있으므로 tesseract에 대한 독립 실행 형 호출 스크립트로도 유용합니다. 또한 스크립트로 사용되는 경우 Python-tesseract는 인식 된 텍스트를 파일에 쓰는 대신 인쇄합니다.

## 1. 다운로드
[tesseract-ocr-w64-setup-v5.0.0-alpha.20210506.exe ](https://digi.bib.uni-mannheim.de/tesseract/tesseract-ocr-w64-setup-v5.0.0-alpha.20210506.exe)


## 2. Install
설치 중 Additional language data (download) 옵션에서 Korean 추가

![1](https://user-images.githubusercontent.com/89845801/148063692-0e91fa76-0b0e-4710-822a-868dce708821.png)

환경변수 Path에 C:\Program Files\Tesseract-OCR 추가

![2](https://user-images.githubusercontent.com/89845801/148063697-3474853a-870e-4aac-83cd-5bfabf99ec1b.png)

## 설치 확인
cmd or powershell에서 확인 가능
```
tesseract --version
```
![3](https://user-images.githubusercontent.com/89845801/148063927-f0ddd250-64b3-46d9-b3c2-7c8ccc6c5ceb.png)


## 3. pytesseract install
python 에서 사용하기 위해 pytesseract 설치
```
pip install pytesseract
```

## 4. Python으로 테스트
**코드**
```
from PIL import Image
import pytesseract

pytesseract.pytesseract.tesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract' 
img = Image.open('test.png') 
text = pytesseract.image_to_string(img,lang='kor+eng') 

print (text)
```

**예제**

![4](https://user-images.githubusercontent.com/89845801/148065522-ca7825c2-6413-4619-a5d6-5a544030d79d.png)

**결과**

![5](https://user-images.githubusercontent.com/89845801/148065526-93cc5278-ac9f-4289-971d-54149b698de2.png)




## OpenCV
OpenCV(Open Source Computer Vision)은 오픈 소스 컴퓨터 비전 라이브러리이다. 원래는 인텔이 개발하였다. 윈도, 리눅스 등의 여러 플랫폼에서 사용할 수 있다. 실시간 이미지 프로세싱에 중점을 둔 라이브러리이다. 

**예제 이미지**

![6](https://user-images.githubusercontent.com/89845801/148070209-cac67fb0-b57c-4bdc-9fda-8b15fbe64da4.png)

번호판의 글자에 윤곽선을 잡아주기 위해 먼저 OpenCV라이브러리를 이용하여 원본 이미지에 전처리 과정을 진행 한다.

먼저 컬러 이미지를 Gray 이미지로 바꿔주는 것이 필요하다. RGB 색상 공간으로 볼때, 컬러 이미지의 모든 색은 R(빨간색)+G(녹색)+B(파란색)의 색을 조합해 표현 한다. 3가지 색상값을 1/3로 나누어 주거나, R,G,B 중 하나의 값만으로 표현하면 Gray 이미지로 표현할 수 있다.

```
img = cv2.imread('C:/Users/river/GrrUJU/uju/python/img/6.png', cv2.IMREAD_COLOR)
copy_img=img.copy()
img2 = cv2.cvtColor(img,cv2.COLOR_BGR2GRAY)
```

Gray 이미지를 얻은 후, 필터를 적용시켜 윤곽선을 더 잘 잡을 수 있도록 한다. (가우시안 Blur 필터 적용)
```
blur = cv2.GaussianBlur(img2,(3,3),0)
cv2.imwrite('blur.jpg',blur)
```

![blur](https://user-images.githubusercontent.com/89845801/148089784-db3c3d8b-43f4-4220-a848-6e539fc82396.jpg)

가우시안 필터 적용 전과 후의 차이가 느껴지지 않는다.
사람의 눈으로는 크게 차이가 느껴지지 않지만, 실제 엣지검출이나 영상처리과정에서 큰 영향을 끼친다고 한다...

전처리 된 사진에서 엣지를 검출한다.

```
canny = cv2.Canny(blur,100,200)
cv2.imwrite('canny.jpg',canny)
```

![canny](https://user-images.githubusercontent.com/89845801/148090046-0eb0038f-c056-428e-9d04-d639e2c3c515.jpg)

