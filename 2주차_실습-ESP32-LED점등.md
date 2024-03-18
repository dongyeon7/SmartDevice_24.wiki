목차
------
* 아두이노 IDE 설치
* CP210x 드라이버 설치
* ESP32 설정
* LED점등 실습
* 후기

아두이노 IDE 설치
-------
https://www.arduino.cc/en/software
이 사이트로 들어가 아두이노 프로그램을 설치합니다.
![캡처](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/6e46cbf1-69c4-4fce-ae1a-a2e3a0a0af82)
이곳에서 자신 컴퓨터 운영체제에 맞게 다운로드를 받을 수 있습니다.

CP210x 드라이버 설치
---------
https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads
![드라이버](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/83e48cf6-5dec-435b-94d2-32d4c8fb1a83)
이 사이트에서 마찬가지로 운영체제에 맞는 드라이버를 다운로드 받습니다.

ESP32 설정
--------
장치 관리자에 들어가 CP2102 USB to UART Bridge Controller 우클릭 후 드라이버 업데이트를 눌러 다운받은 cp201x드라이버로 업데이트를 하면 됩니다.
![fsdafsda](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/dd06c432-2f95-40a0-bd2b-5ba3af368666)

정상적으로 드라이버 업데이트를 시키면 이렇게 뜨게됩니다.

![ASDF](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/ad2cb197-b6d2-4056-b58c-1c2f69247cec)

다시 아두이노로 돌아가 보드매니저에서 ESP32 by Espressif를 다운받습니다.

![fqeqef](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/7f1139cb-9eb1-4671-bdd0-7c865507d79c)

상단에 포트 선택으로 들어간 후

![sfda](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/053d650b-70fd-4904-86ce-9e2693f90192)

이런식으로 선택해 주시면 준비가 끝납니다.

LED점등 실습
---------
#실습내용

실습내용은 아두이노 프로그램으로 코드를 작성하여 ESP32에 내장되어 있는 LED를 깜빡거리게 점등 시키는 것 입니다.

#코드
![fweaawef](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/b34b6b78-26e4-4a29-b053-17c3153f7f9d)
코드는 파일에 있는 예제 blink를 사용하면 됩니다.

![dgsf](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/391d98f8-5718-4c1d-854c-4eef6da64938)
이런 식으로 나오게 되고 왼쪽 위 화살표를 누르게 되면 정상적으로 led가 점등 되게 됩니다.


https://github.com/dongyeon7/SmartDevice_24/assets/127084923/2927a09a-718f-4dac-8fa1-c3810d78a924


![fsdsdafdfs](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/db38241f-b757-41ac-a372-67d7aa49b9c0)

![fsdsdafdfs](https://github.com/dongyeon7/SmartDevice_24/assets/127084923/0327fd40-2510-4c9f-a386-f05d0f22d726)

켜지고 꺼지는 시간 사이를 0.5초로 설정하여 보기도 하였습니다.

https://github.com/dongyeon7/SmartDevice_24/assets/127084923/4129a38a-0f55-4e3a-b491-9e1f89a80058

후기
--------
아두이노에서 코드를 작성하여서 LED점등을 확인하며 코드의 이해도와 esp32에 대한 조작방법을 알게되었습니다. 앞으로 더 많은 실습을 통하여 더 많은 코드에 대해 배워보고 여러 스마트디바이스에 대해 알아보고 싶습니다.



