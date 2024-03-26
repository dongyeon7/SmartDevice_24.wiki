목차
------
* 실습키트 구성품 & esp32 설명
* LED PIN 점멸 (디지털 출력)
* LED PIN 점멸 (아날로그 출력)
* 버튼으로 LED 키기
* 가변저항 모듈로 LED 밝기 조절
* 후기


실습키트 구성품 & esp32 설명
---------------------

실습키트 구성품
![315048156-1cb958bc-d410-449d-8420-e889e1cc77dd](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/91ebfa14-c3b1-4d02-a40f-a2e0f182ebf7)

ESP32 설명
![316822822-270ee2db-60d4-42cd-b78b-365412ae7160](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/8d81c7e2-2137-40ef-9727-342fafe92fa5)

GPIO(General Purpose Input Output)
1. ESP32 칩은 다양한 기능을 가진 48핀과 함께 제공된다.
2. DOIT ESP32 DEVKIT V1의 경우 30개의 핀이 노출되어 사용 가능하다.
3. ESP32 Devkit은 EN, VIN, 3V3, GND핀 및 입력 전용핀(34, 35, 36, 39)을 제외한 모든 핀을 디지털 출력 및 아날로그 출력으로 사용할 수 있다.
4. 아두이노와 동일하게 PWM출력을 지원하며, 추가로 DAC(Digital-to-Analog Converter)를 지원한다.
