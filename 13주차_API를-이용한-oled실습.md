# 목차
* 정의
* 미세먼지 공공 데이터를 활용하여 OLED 디스플레이에 아이콘 표시
* OLED 디스플레이에 미세먼지 상태 표시

# 정의

## API

API(application programming interface 애플리케이션 프로그래밍 인터페이스, 응용 프로그램 프로그래밍 인터페이스)는 컴퓨터나 컴퓨터 프로그램 사이의 연결이다. 일종의 소프트웨어 인터페이스이며 다른 종류의 소프트웨어에 서비스를 제공한다. 

쉽게 말해 라이브러리에 접근하기 위한 규칙들을 정의한 것으로 프로그래머가 라이브러리가 제공하는 여러 함수를 이용하여 프로그램을 작성할 때 해당 함수의 내부 구조는 알 필요 없이 단순히 API에 정의된 입력 값을 주고 결과 값을 사용할 수 있게 해준다.

# 미세먼지 공공 데이터를 활용하여 OLED 디스플레이에 아이콘 표시

![미세먼지](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/1553f648-baa0-45fb-a446-ea707a51f070)

공공데이터포털에 들어가서 미세먼지 검색한다.

![대기오염정보](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/8ecc99bd-83e9-45fc-931d-35d21129f88d)
이 창을 들어간다.

![활용목적](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/639ff11b-047d-466c-ac83-847f8b28e5d9)

활용 목적을 연구로 하여 활용 신청을 하면 된다.

![인증키](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/fdc7f03e-cdb6-4da8-b179-01d96d8ac8dc)

## 회로

![334676357-c3dda404-6a30-4a7c-b4b9-798b679cb8cd](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/e03adb20-95d4-4259-ad36-5df02df303b1)

## 코드
![dafadf](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/760f7aca-978f-4730-9a75-9b9230e4c253)
images.h를 같은 폴더에 넣고 업로드하면 된다.

```
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#include "images.h"  // 이미지 파일을 포함하는 헤더 파일

#define SCREEN_WIDTH 128  // OLED 디스플레이의 너비 (픽셀 단위)
#define SCREEN_HEIGHT 32  // OLED 디스플레이의 높이 (픽셀 단위)

#define OLED_RESET -1        // 리셋 핀 번호 # (아두이노 리셋 핀을 공유하는 경우 -1)
#define SCREEN_ADDRESS 0x3C  //128x64의 경우 0x3D, 128x32의 경우 0x3C
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

void setup() {
  Serial.begin(115200);

  // SSD1306_SWITCHCAPVCC = 내부적으로 3.3V에서 디스플레이 전압 생성
  if (!display.begin(SSD1306_SWITCHCAPVCC, SCREEN_ADDRESS)) {
    Serial.println(F("SSD1306 allocation failed"));
    for (;;)
      ;  // OLED초기화 실패시, 더 이상 진행하지 않음
  }

  // 초기 디스플레이 버퍼 내용을 화면에 표시합니다.
  // 라이브러리는 이를 Adafruit 스플래시 화면으로 초기화합니다.
  display.display();
  delay(2000);  // 2초간 대기

  display.clearDisplay();       // 디스플레이 지우기

  display.drawBitmap(
    0,
    0,
    VeryGood, 32, 32, 1);  // VeryGood 이미지를 디스플레이에 그리기

  display.drawBitmap(
    32,
    0,
    Good, 32, 32, 1);  // Good 이미지를 디스플레이에 그리기

  display.drawBitmap(
    64,
    0,
    Bad, 32, 32, 1);  // Bad 이미지를 디스플레이에 그리기

  display.drawBitmap(
    96,
    0,
    VeryBad, 32, 32, 1);  // VeryBad 이미지를 디스플레이에 그리기

  display.display();
}

void loop() {
}
``` 
## 결과
![fasdasdfasdfasdf](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/50826e5d-9ed2-4cba-a15e-835f2f6072da)




