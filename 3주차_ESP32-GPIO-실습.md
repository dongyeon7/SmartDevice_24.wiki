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

1. GPIO(General Purpose Input Output)
2. ESP32 칩은 다양한 기능을 가진 48핀과 함께 제공된다.
3. DOIT ESP32 DEVKIT V1의 경우 30개의 핀이 노출되어 사용 가능하다.
4. ESP32 Devkit은 EN, VIN, 3V3, GND핀 및 입력 전용핀(34, 35, 36, 39)을 제외한 모든 핀을 디지털 출력 및 아날로그 출력으로 사용할 수 있다.
5. 아두이노와 동일하게 PWM출력을 지원하며, 추가로 DAC(Digital-to-Analog Converter)를 지원한다.

실습
----------
LED PIN 점멸 (디지털 출력)
![315052767-f850c524-1693-46c4-a3d3-c1b66f2c461c](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/2d0330bd-b87a-47e7-8c9a-5b846c285b87)

<pre>
<code>
const int ledPin = 4;  // LED 핀 번호 설정

void setup() {
  // LED 핀을 출력으로 초기화
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH); // ledPin에 HIGH값 쓰기
  delay(1000);                // 1초 대기
  digitalWrite(ledPin, LOW);  // ledPin에 LOW값 쓰기
  delay(1000);                // 1초 대기
}
<pre>
<code>

https://github.com/dongyeon7/SmartDevice_24/assets/127084923/f5eb92c6-22f8-4c5a-a2f4-0d0c5c11da7f

LED PIN 점멸 (아날로그 출력)
![315052767-f850c524-1693-46c4-a3d3-c1b66f2c461c](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/5b24c599-4749-4c60-8e25-7df1a7672f1f)


<pre>
<code>
const int ledPin = 4; // LED 핀 번호

void setup() {
  pinMode(ledPin, OUTPUT);  // LED 핀을 출력으로 초기화
}

void loop() {
  for (int i = 0; i <= 255; i++) {
    // PWM으로 LED 밝기 변경
    analogWrite(ledPin, i);
    delay(15);
  }
  // LED 밝기 감소
  for (int i = 255; i>= 0; i --) {
    // PWM으로 LED 밝기 변경
    analogWrite(ledPin, i);
    delay(15);
  }
}
<pre>
<code>


