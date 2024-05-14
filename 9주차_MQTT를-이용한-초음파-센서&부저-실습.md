# 목차
* 정의
* 초음파 센서 거리 측정
* MQTT 초음파 센서값 서버 연결
* 능동 부저 실습

# 정의

## MQTT

MQTT(Message Queuing Telemetry transport)는 저대역폭 환경에서 M2M (machine to machine) 원격 측정을 위해 설계된 경량 발행-구독 메시징 프로토콜이다. 주로 센서 데이터 수집, 제어 시스템, 실시간 모니터링 등의 IoT 및 M2M 응용 프로그램에서 사용된다. 이는 IoT 생태계에서 중요한 역할을 하고 있으며, 다양한 IoT 장치 간의 통신을 가능하게 한다.
![다운로드](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/8390b4ac-fd95-4a01-8e33-06275c209326)

### 특징
무선으로 네트워크에 연결된 비교적 단순한 기기들간의 간단한 소통을 목적으로 만들어진 만큼 리소스를 매우 적게 요구하기 때문에 사물인터넷에 최적화된 프로토콜이다. 헤더가 작게는 단 2바이트일 정도로, HTTP와는 비교도 안되게 작다.

통신은 '브로커'라고 불리는 서버에 의해 중계되며, 클라이언트들은 임의의 '토픽'을 '구독(subscribe)'하거나 토픽에 메시지를 '게시(publish)'하는 식으로 상호간에 통신한다. 어느 한 클라이언트가 메세지(payload)를 퍼블리싱 하면 브로커(서버)는 해당 토픽을 구독중인 클라이언트들에게 메시지를 보낸다. 이는 마치 인터넷 게시판이나 RSS피드의 작동 방식과 비슷한데, 이러한 구조와 단순하고 가벼운 프로토콜 덕분에 IoT 개념을 탑재한 수많은 기기들 간의 유연한 통신이 가능할 것으로 기대된다.무선으로 네트워크에 연결된 비교적 단순한 기기들간의 간단한 소통을 목적으로 만들어진 만큼 리소스를 매우 적게 요구하기 때문에 사물인터넷에 최적화된 프로토콜이다. 헤더가 작게는 단 2바이트일 정도로, HTTP와는 비교도 안되게 작다.

통신은 '브로커'라고 불리는 서버에 의해 중계되며, 클라이언트들은 임의의 '토픽'을 '구독(subscribe)'하거나 토픽에 메시지를 '게시(publish)'하는 식으로 상호간에 통신한다. 어느 한 클라이언트가 메세지(payload)를 퍼블리싱 하면 브로커(서버)는 해당 토픽을 구독중인 클라이언트들에게 메시지를 보낸다. 이는 마치 인터넷 게시판이나 RSS피드의 작동 방식과 비슷한데, 이러한 구조와 단순하고 가벼운 프로토콜 덕분에 IoT 개념을 탑재한 수많은 기기들 간의 유연한 통신이 가능할 것으로 기대된다.

# 초음파 센서 거리 측정

![68747470733a2f2f6966682e63632f672f6b416a5070372e6a7067](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/6ad9d973-76df-4e8d-959e-3ba72bdf4d5a)

초음파 센서를 통해 거리를 측정하는 것이다. 코드는 다음과 같다.


```
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}
```

![KakaoTalk_20240515_002236230](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/d8704a26-6944-42ca-9f79-216cea30211d)
1초 간격으로 센서와 사물의 거리를 측정한다.

# MQTT 초음파 센서값 서버 연결

코드

```
#include <WiFi.h>          //Wi-Fi 연결 관련 라이브러리
#include <PubSubClient.h>  //MQTT 프로토콜을 사용하기 위한 라이브러리

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqttPort);

  pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
  // 트리거 핀 초기화
  pinMode(trigPin, OUTPUT);
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
}

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // 클라이언트가 메시지를 처리하고 서버와 연결 유지
  client.loop();

  long now = millis();
  if (now - lastMsgTime > 1000) {  //1초 간격
    lastMsgTime = now;
    // 초음파 센서 값을 읽어옵니다.
    float sensorValue = readUltrasonicSensor();
    char sensorString[8];
    dtostrf(sensorValue, 1, 2, sensorString);
    client.publish("user1/esp32/ultra", sensorString);
  }
}

float readUltrasonicSensor() {
  // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 에코 핀에서 펄스의 지속 시간을 측정합니다.
  pinMode(echoPin, INPUT);
  float duration = pulseIn(echoPin, HIGH);

  // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
  float distance = duration * 0.0343 / 2.0;

  return distance;
}
```
![faeefa](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/80b0beaf-6318-4eb0-bb55-5161bca8cb35)
![eqfqefqfe](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/cb55aca4-572d-4b81-b01e-1eef476438b3)
![dfsadsf](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/9c8824d5-6f40-48ea-8ca0-3f2708ac2483)

# 능동 부저 실습

![dfsaadfdfaadf](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/5b09570d-a355-4ebc-9756-26e03675f2a9)

코드
```
const int buzzerPin = 2; //led 핀 번호 설절
 
void setup (){
  pinMode (buzzerPin,OUTPUT );//buzzerPin 을 출력으로 설정
}
 
void loop (){
  digitalWrite (buzzerPin, HIGH ); //buzzerPin 에 HIGH 값 쓰기
  delay (500 ); // 0.5 초 기다리기
  digitalWrite (buzzerPin, LOW ); //buzzerPin 에 LOW 값 쓰기
  delay (1000 ); // 1 초 기다리기
}
```

https://github.com/dongyeon7/SmartDevice_24/assets/127084923/2678fd34-3004-4174-b912-bd94b5b2746c





