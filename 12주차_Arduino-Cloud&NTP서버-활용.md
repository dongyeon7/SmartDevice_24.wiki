# 목차
* 정의
* 실습
* 아두이노 클라우드 설정  
* 아두이노 클라우드를 통한 LED와 온도 모듈 제어
* OLED 디스플레이 문자 출력 실습
* OLED 디지털 시계 실습

# 정의

## NTP

네트워크 타임 프로토콜(Network Time Protocol, NTP)은 패킷 교환, 가변 레이턴시 데이터 네트워크를 통해 컴퓨터 시스템 간 시간 동기화를 위한 네트워크 프로토콜이다.

1985년 이전부터 작동해 온 NTP는 현재까지 쓰여온 가장 오래된 인터넷 프로토콜 가운데 하나이다. NTP는 델라웨어 대학교의 데이비드 L. 밀스가 설계하였다.

# 아두이노 클라우드 설정  

https://cloud.arduino.cc/
사이트 로그인후 클라우드로 접속합니다.
![1](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/5c2c8110-3547-4ec6-bac1-9e1806413e49)

## 프로젝트 생성

things 에서 create things로 들어가서 Add variable를 해줍니다.
![2](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/dc8d8ba0-e0b0-40f9-a380-7ee39f59d194)<br>
![3](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/b19fd256-4e80-408a-9475-61d4cccd75c7)<br>
led_state와 temperature을 추가해줍니다.
Associated Device'에서 Select Device 클릭 Third party device 클릭
![1](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/63c22253-2d3f-415a-88a7-971326e1becf)
esp32로 설정한다.
![2](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/d3003101-77d7-4f64-a857-24e434aa601a)
시크릿코드를 저장해둔다.
![3](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/a5f39069-9811-407c-90b3-39e6350067a5)

## 네트워크 설정

Network 에서 Configure 클릭<br>
![4](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/2c2a3e9a-f99e-4e19-9277-5a2a87bdd050)<br>
와이파이 아이디와 비번, 아까 복사해둔 스크릿코드를 입력한다.

# 아두이노 클라우드를 통한 LED와 온도 모듈 제어

## 회로
<img width="413" alt="333249840-7f06271e-34b2-4c39-9b74-0b04f04274af" src="https://github.com/dongyeon7/SmartDevice_24/assets/127084923/aa34f3ee-b6da-427a-8423-819543929bf1">

## 코드

```
#include "thingProperties.h"
#include "DHT.h"

int led_pin = 23; // led 핀 번호
int dh11_pin = 13; // DHT11 센서 핀 번호

DHT dht(dh11_pin, DHT11);

void setup() {
  pinMode(led_pin, OUTPUT); // led 핀 출력 모드로 설정
  dht.begin(); // DHT 센서 초기화
  Serial.begin(9600);
  delay(1500);

  initProperties();

  // Arduino Cloud와 연결
  ArduinoCloud.begin(ArduinoIoTPreferredConnection);

  setDebugMessageLevel(2);
  ArduinoCloud.printDebugInfo();
}

void loop() {
  ArduinoCloud.update();

  temperature = dht.readTemperature(); // temperature 값을 클라우드에 업데이트

  if (isnan(temperature)) {
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }

  Serial.print(F("Temperature: "));
  Serial.println(temperature);

  delay(1000);
}

void onLedStateChange()  { // 아두이노 클라우드의 대시보드에서 led_state 값을 변경하면 'onLedStateChange()' 호출

  Serial.print("LED state is changed : ");
  Serial.println(led_state);
  if (led_state) {
    digitalWrite(led_pin, HIGH); // led 켜기
  }
  else {
    digitalWrite(led_pin, LOW); // led 끄기
  }
}
```

![code](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/b5863dba-c0b8-4c84-9339-c07468b17c10)

코드를 작성하고 스케치를 업로드하려면 Create Agent가 필요해서 다운 받기위해 아래에 learn more를 들어가서 다운로드 받으면 된다.
![learn more](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/8827a016-717d-4180-b7ae-eafefe2a0d5c)

Dashboard 탭에서 CREATE DASHBOARD를 들어가서 add를 눌러 위젯을 추가할 수 있다.
![위젯](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/dd61e05b-74bb-4a73-bc0c-c30a97efb270)
switch 위젯으로 led_state를 제어할 수 있고 chart 위젯으로 temperature차트를 확인 할 수 있다.
![result](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/30065f78-8959-421d-9197-1d20558fe05c)

# OLED 디스플레이 문자 출력 실습

## 회로
<img width="295" alt="333268934-56f514db-d929-411c-98c9-9bf2349bdc7c" src="https://github.com/dongyeon7/SmartDevice_24/assets/127084923/e3f71564-6e0d-4b8e-b5a1-b9109ae0bffe">

<b>Adafruit_SSD1306', 'Adafruit_GFX 를 라이브러리에서 설치 해준다.</b>

## 코드

```
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
    Serial.begin(9600);

    // OLED 디스플레이 초기화
    if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
        Serial.println("SSD1306 오류");
        while (true);
    }

    // OLED 디스플레이 클리어
    display.clearDisplay();
}

void loop() {
    // "Hello, World!"를 크기가 다른 두 개의 텍스트로 표시
    display.clearDisplay();
    
    // 크기 6의 폰트로 텍스트 표시
    display.setTextSize(1);
    display.setTextColor(WHITE);
    display.setCursor(0, 0);
    display.println("Hello, World!");

    // 크기 8의 폰트로 텍스트 표시
    display.setTextSize(2);
    display.setTextColor(WHITE);
    display.setCursor(0, 15);
    display.println("Hello, World");

    display.display();
    delay(2000);
}
```
<b>결과</b>

![KakaoTalk_20240605_014837347](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/b4baa026-fe43-48fa-a8e7-0bc3255226d1)


