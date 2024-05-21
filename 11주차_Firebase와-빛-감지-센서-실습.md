# 목차
* 정의
* Firebase 등록
* 빛 감지 센서 값 읽기
* 빛 감지 센서값 데이터 로깅
* 빛 센서 값 변화량 실시간 표시 앱 만들기

# 정의

## 데이터베이스

여러 사람에 의해 공유되어 사용될 목적으로 통합하여 관리되는 데이터의 집합을 말한다. 자료항목의 중복을 없애고 자료를 구조화하여 저장함으로써 자료 검색과 갱신의 효율을 높인다. 현대적인 의미의 데이터베이스 개념을 확립한 사람은 당시 제너럴일렉트릭사에 있던 C.바크만으로 그는 1963년 IDS(Integrated Data Store)라는 데이터베이스 관리시스템을 만들었다.

-데이터 저장: 데이터베이스를 사용하여 장치에서 생선된 데이터 저장, 데이터 장기적으로 보존하고 분석, 추세 식별 및 장치 성능 모니터링에 활용<br>
-데이터 공유: 장치 간 데이터를 공유하여 상호 작용 가능<br>
-데이터 분석: 데이터 분석 결과를 바탕으로 장치 성능 개선 가능<br>
-데이터 보안: 무단 액세스, 사용, 공개, 중단, 수정 또는 파괴로부터 데이터를 보호<br>
-데이터 백업: 정기적인 백업을 통해 데이터 손실 방지, 중요한 정보를 복구할 수 있는 안정성

# Firebase 등록

https://firebase.google.com/?hl=ko 주소로 들어간다.
![1](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/e37f0411-04f6-485f-aba4-8e1c27877150)
![2](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/7a2f2629-bc99-4dbd-9195-3918ca621cf8)
![3](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/4e103143-6e15-47e2-8cb9-ee9bb3a283ef)
![4](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/efe95a1a-268f-4567-9c32-601896ff40ac)
![5인증등록](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/a4d4237a-d5b9-4474-86da-01ad2cb2e6c6)<br>
*API코드*
![6](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/62396223-8fe8-4382-b672-d93bd6832090)
<br>코드 실행전 라이브러리 매니저를 설치해준다. <br>
![7](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/a52c6ac5-a9e5-4336-b70d-c92622400643)

## 코드 
```
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "https://esp32-led-d38bd-default-rtdb.firebaseio.com/" // 데이터베이스 
URL
#define FIREBASE_AUTH " " // 웹 API 키
#define WIFI_SSID "dahye"
#define WIFI_PASSWORD "wifipassword"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
delay(10);
// Wi-Fi 네트워크에 연결 시작
Serial.println();
Serial.print("연결 중인 Wi-Fi: ");
Serial.println(WIFI_SSID);

WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

while (WiFi.status() != WL_CONNECTED) {
delay(500);
Serial.print(".");
}

Serial.println("");
Serial.println("Wi-Fi 연결됨");
Serial.println("IP 주소: ");
Serial.println(WiFi.localIP());
}

void setup() {
// 시리얼 통신 초기화
Serial.begin(115200);

// WiFi 연결
setup_wifi();

// API 키를 할당합니다.(필수)
config.api_key = FIREBASE_AUTH;

//RTDB URL을 할당합니다.(필수)
config.database_url = FIREBASE_HOST;

/* Sign up */
if (Firebase.signUp(&config, &auth, "", "")){
Serial.println("ok");
signupOK = true;
}
else{
Serial.printf("%s\n", config.signer.signupError.message.c_str());
}

// 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
config.token_status_callback = tokenStatusCallback; 

Firebase.begin(&config, &auth);
Firebase.reconnectWiFi(true);
// 내장 LED 핀 설정
pinMode(LED_PIN, OUTPUT);

// "/ledState" 경로를 0으로 초기화
if (Firebase.ready() && signupOK)
{
if (Firebase.RTDB.setInt(&firebaseData, "/ledState", 0)){
  Serial.println("PASSED");
  Serial.println("PATH: " + firebaseData.dataPath());
  Serial.println("TYPE: " + firebaseData.dataType());
 }
else {
  Serial.println("FAILED");
  Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
// Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
if (Firebase.ready() && signupOK && \
(millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
{
sendDataPrevMillis = millis();

// Firebase에서 LED 상태 가져오기
int ledState = 0;
if (Firebase.RTDB.getInt(&firebaseData, "/ledState")) {
  if (firebaseData.dataType() == "int") {
    ledState = firebaseData.intData();
    Serial.println(ledState);
    if (ledState == 1) {
      digitalWrite(LED_PIN, HIGH);
    } else {
      digitalWrite(LED_PIN, LOW);
    }
   }
 }
else {
    Serial.println(firebaseData.errorReason());
   }
  }
}
```

Firebase Realtime DataBase에 들어가 ledState값을 0이나 1로 변경하며 led가 켜지고 꺼지는지 확인할 수 있다.

# 빛 감지 센서 값 읽기
![사진](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/c5d8d619-ed78-4eb2-a032-9501342d0b0a)
## 코드
```
int sensorPin = 34;
int value = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  value = analogRead(sensorPin);

  Serial.println(value);

  delay(500);
}
```
빛을 인식하여 그래프가 나오게 된다
![차트](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/d4e6a24b-37af-4642-9d36-2fc5b52a57b4)

# 빛 감지 센서값 데이터 로깅

코드
```
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host" //"https://esp32-light-sensor-49d0d-default-rtdb.firebaseio.com/"
#define FIREBASE_AUTH "your_firebase_auth"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"

// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

/// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org";

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 20초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
  time_t now;
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    //Serial.println("Failed to obtain time");
    return (0);
  }
  time(&now);
  return now;
}

void setup() {
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();
  configTime(0, 0, ntpServer);

  // API 키 할당 (필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL 할당 (필수)
  config.database_url = FIREBASE_HOST;

  Firebase.reconnectWiFi(true);
  fbdo.setResponseSize(4096);

  /* 회원 가입 */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
  config.token_status_callback = tokenStatusCallback;

  // 토큰 생성 최대 재시도 횟수 할당
  config.max_token_generation_retry = 5;

  // Firebase 인증 및 설정과 함께 라이브러리 초기화
  Firebase.begin(&config, &auth);
}

void loop() {

  // Send new readings to database
  if (Firebase.ready() && signupOK
      && (millis() - sendDataPrevMillis > timerDelay
          || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // 현재 타임스탬프 가져오기
    timestamp = getTime();
    Serial.print("time: ");
    Serial.println(timestamp);

    parentPath = databasePath + "/" + String(timestamp);

    json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
    json.set(timePath, String(timestamp));
    Serial.println("Set json... ");
    if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
      Serial.println("ok");
    else
      Serial.println(fbdo.errorReason());
  }
}
```
코드를 실행하면
![rasdf](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/d61b1646-d534-4577-b4b4-541a610b2ee6)

<br>room1 폴더에 60초마다 새로운 노드를 생성하게 된다.<br>

# 빛 센서 값 변화량 실시간 표시 앱 만들기

![웹추가](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/3e5553e3-e4f2-4185-8b7e-729a24a42d74)
![스크립트](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/e32ee356-a6fb-48af-a555-4553335fcfdd)

앱 이름을 정하여 만들고 <script> 태그 사용선택 후 복사해 둡니다.

## 코드

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
    <meta http-equiv="Pragma" content="no-cache" />
    <meta http-equiv="Expires" content="0" />
    <title>ESP 데이터 기록 Firebase 앱</title>
    <style>
        #chart_div {
            width: 1200px;
            height: 500px;
        }

        #gauge_div {
            height: 300px;
        }

        div {
            display: table;
            margin-right: auto;
            margin-left: auto;
        }
    </style>
    <!-- Firebase SDK 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>

    <!-- 필요한 Firebase 기능만 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-auth.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

    <script type="module">
        import { initializeApp } from "firebase/app";
    // 웹 앱의 Firebase 구성
    const firebaseConfig = {
         apiKey: "your_API",
         authDomain: "esp32-light-sensor-723cb.firebaseapp.com",
         projectId: "esp32-light-sensor-723cb",
         storageBucket: "esp32-light-sensor-723cb.appspot.com",
         messagingSenderId: "11757607492",
         appId: "1:11757607492:web:405776f52f8b78c1c6ba11"
    };

    // Firebase 초기화
    const app = initializeApp(firebaseConfig);
    </script>
</head>
<body>
    <!-- 차트를 위한 컨테이너 -->
    <div>
        <div id="chart_div"></div>
    </div>
    <div>
        <div id="gauge_div"></div>
    </div>
    <script type="text/javascript"
            src="https://www.gstatic.com/charts/loader.js"></script>
    <script>
        // 현재 차트 패키지 로드
        google.charts.load('current', {
        packages: ['corechart', 'line', 'gauge'],
        });
		    // API가 로드되었을 때 콜백 함수 설정
    google.charts.setOnLoadCallback(drawChart);

    function drawChart() {
    // 기본 값으로 데이터 객체 생성
    let data = google.visualization.arrayToDataTable([
    ['Time', 'Light Sensor'],
    ["00:00", 0],
    ]);

    let gauge_data = google.visualization.arrayToDataTable([
    ['Light Sensor'],
    [0],
    ]);

    // 제목, 색상 등이 포함된 옵션 객체 생성
    let options = {
    max: 2048, //4096,
    hAxis: {
    //textPosition: 'none',
    },
    vAxis: {

    },
    };

    // 차트 그리기
    let chart = new google.visualization.LineChart(
    document.getElementById('chart_div')
    );
    chart.draw(data, options);

    let gauge_chart = new google.visualization.Gauge(
        document.getElementById('gauge_div')
    );
    gauge_chart.draw(gauge_data, options);

    // 데이터베이스 경로
    var dbPath = 'room1';

    // 데이터베이스 참조
    var dbRef = firebase.database().ref(dbPath);

    // 표시할 최대 데이터 행 수
    let maxDatas = 50;

    // 최신 측정값 가져와서 차트에 표시 (표시되는 측정값 수는 chartRange 값에 해당)
    dbRef.orderByKey().limitToLast(maxDatas).on('child_added', snapshot =>{
    var jsonData = snapshot.toJSON(); // 예: {lightsensor: 2502, timestamp:1641317355}

    // 값 저장
    var lightsensor = Number(jsonData.lightsensor);
    var timestamp = epochToDateTime(jsonData.timestamp);

    // 차트에 값 표시
    if (data.getNumberOfRows() > maxDatas) {
    data.removeRows(0, data.getNumberOfRows() - maxDatas);
    }
    data.addRow([timestamp, lightsensor]);
    chart.draw(data, options);

    gauge_data.setValue(0, 0, lightsensor);
    gauge_chart.draw(gauge_data, options);
    });
    }
    // 에포크 Time을 JavaScript Date 객체로 변환
    function epochToJsDate(epochTime){
    return new Date(epochTime*1000);
    }

    // Time을 사람이 읽을 수 있는 형식 (HH:MM)으로 변환
    function epochToDateTime(epochTime) {
    var epochDate = new Date(epochToJsDate(epochTime));
    var dateTime =
    ("00" + epochDate.getHours()).slice(-2) +
    ":" +
    ("00" + epochDate.getMinutes()).slice(-2);
    return dateTime;
    }
    </script>
</body>
</html>
```
<script>태그에 아까 앱 생성때 복사한 코드를 입력한다.

index.html로 이름을 바꾸고 실행시키면
![waeffweafwea](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/932977c2-9197-4978-93f1-7045e30ea35e)


