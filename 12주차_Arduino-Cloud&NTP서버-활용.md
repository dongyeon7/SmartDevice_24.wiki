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

<img width="413" alt="333249840-7f06271e-34b2-4c39-9b74-0b04f04274af" src="https://github.com/dongyeon7/SmartDevice_24/assets/127084923/aa34f3ee-b6da-427a-8423-819543929bf1">

