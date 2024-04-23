# 목차
* 용어
* ESP 실습
* 소감

# 용어

## ip

IP는 (Internet Protocol)의 약자이다. <br>인터넷에 연결되어 있는 각 컴퓨터는 숫자로 이루어진 고유 주소를 갖고 있습니다. 이것을 IP 주소라고 부릅니다. <br> IP 주소(현재 주로 사용하는 IPv4의 경우를 기준으로 합니다.)는 '123.456.789.101' 처럼 숫자와 '.'으로 이루어져 있습니다. <br> 각각의 수는 0부터 255 사이의 값을 가집니다.

## 포트

포트(port)는 "논리적인 접속장소", 특히 인터넷 프로토콜인 TCP/IP를 사용할 때에는 클라이언트 프로그램이 네트워크 상의 특정 서버 프로그램을 지정하는 방법으로 사용된다. 네트워크 상에서 통신을 할 때 IP를 토대로 해당 서버가 있는 컴퓨터에 접근한다.

인터넷 주소는 IP 이다. 123.123.134.124 과 같은 32비트 숫자이다. 한 개의 호스트, 즉 아이피를 가지고 있는 컴퓨터(또는 서버)에서 여러가지 인터넷 서비스를 할 수 있다. 대표적으로 인터넷 웹 서비스 , 메일 서비스, DNS서비스 , FTP 서비스 등이 있다. 한 개의 호스트로 오는 패킷이 어떤 서비스에 대한 요청인지 파악하기 위해서 포트번호라는 것을 사용한다.

## 포트포워딩

외부에서 이와 같은 공유기에 접속했을 때
외부 IP의 포트를 내부 IP의 포트에 연결하는 과정을 의미한다.
다시 말해, 서로 통신할 수 있도록 포트를 개방하는 것이다.

# ESP 실습

![fasd](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/251c0b1a-49b6-47e0-a7ec-05cbdc91330a)
시작하기에 앞서 ESPAsyncWebSrv 를 다운받아야한다.

## LED점등 1

이 코드는 웹 페이지에 있는 버튼을 누를 때마다 Wifi로 ESP32 보드에 있는 LED를 점등시킨다.

```
// Import required libraries
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>

const char* ssid = "dongdong0713";
const char* password = "12341234";

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <style>
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  </style>
</head>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
</html>
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var){
  //Serial.println(var);
  if(var == "STATE")
  {
    return output2State;
  }
  if(var == "BUTTON"){
    String buttons = "";
    
    if (output2State == "off")
    {
      buttons += "<p><a href=\"/2/on\"> \
                  <button class=\"button\">ON</button></a></p>";
    }
    else
    {
      buttons += "<p><a href=\"/2/off\"> \
                  <button class=\"button button2\">OFF</button></a></p>";
    }
    return buttons;
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);
  
  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
  
  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on 
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  
  // Start server
  server.begin();
}

void loop() {
}
```
![fas](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/73a0fd88-4ddc-49ea-aa94-f3d46e853bfe)
![afsdsdfa](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/cb869f12-844f-4c8e-bf85-0d80f2851d8f)
![KakaoTalk_20240423_230400971](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/b6724903-c550-4a77-98f4-599e2f78f700)


## LED점등 2

이코드는 웹주소 끝에 명령어를 사용하여 점등방식을 바꾸는 코드이다.

```
#include <WiFi.h>
#include <ESPAsyncWebServer.h>
#include <AsyncTCP.h>

const char* ssid = "dongdong0713";          // WiFi 네트워크 이름
const char* password = "12341234";  // WiFi 비밀번호

String output2State = "off";  // GPIO 핀의 초기 상태
const int output2 = 2;        // GPIO 핀 번호

AsyncWebServer server(80);    // 서버 포트 설정

void handleRoot(AsyncWebServerRequest *request) {
  String message = "GPIO 2 state: " + output2State;
  request->send(200, "text/plain", message);
}

void handleGpioOn(AsyncWebServerRequest *request) {
  Serial.println("GPIO 2 ON");
  output2State = "on";
  digitalWrite(output2, HIGH);
  String message = "GPIO 2 changed: ON";
  request->send(200, "text/plain", message);
}

void handleGpioOff(AsyncWebServerRequest *request) {
  Serial.println("GPIO 2 OFF");
  output2State = "off";
  digitalWrite(output2, LOW);
  String message = "GPIO 2 changed: OFF";
  request->send(200, "text/plain", message);
}

void setup() {
  Serial.begin(115200);
  pinMode(output2, OUTPUT);
  digitalWrite(output2, LOW);

  // WiFi에 연결
  WiFi.begin(ssid, password);
  Serial.print("WiFi 연결 중");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.println("연결된 WiFi 네트워크: " + String(ssid));
  Serial.println("IP 주소: " + WiFi.localIP().toString());

  // 루트 경로 설정
  server.on("/", HTTP_GET, handleRoot);

  // GPIO 핀 ON 설정 경로
  server.on("/2/on", HTTP_GET, handleGpioOn);

  // GPIO 핀 OFF 설정 경로
  server.on("/2/off", HTTP_GET, handleGpioOff);

  server.begin();  // 웹 서버 시작
}

void loop() {
  // 메인 코드에 특별한 실행 로직이 없는 경우 loop()는 비워둘 수 있습니다.
}
```
이후 자신의 아이피 주소로 들어가면 GPIO2 현재 상태: off 라고 나와있는데 <br>웹주소창 뒤에 /2/on 을 입력하면 LED가 켜지고 /2/off를 입력하면 LED가 꺼진다 

# 후기
웹페이지를 이용하여 ESP32를 제어하는 것이 신기하였고 다른 사물들도 어떻게 제어할 수 있는지 궁금해졌다. ip에 대해 더 알게된 시간이었다.
