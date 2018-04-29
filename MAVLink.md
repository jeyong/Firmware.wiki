# MAVlink
MAVLink는 Micro Air Vehicle Communication Protocol의 약자로 마이크로 비행체용으로 개발된 가볍고 헤더전용 메시지 마샬링 라이브러리이다.
시리얼 채널로 효율적으로 C 구조체를 패킹하고 이 패킷들을 그라운드 컨트롤 스테이션으로 전송할 수 있다.
MAVLink 생성기는 2009년 초에 로렌츠 마이어가 LGPL 라이센스로 배포하였다.
생성된 결과물은 항상 입력 메시지 스펙과 동일하다.

## 버전
 현재 최신 버전은 MAVLink version 2이며 다음고 같은 특징을 가지고 있다.
  * 256이상의 메시지 ID 지원 (현재 24bit)
  * 패킷 서명(인증)
  * 기존 메시지 확장 지원
  * 가변 길이 array 지원

## 새로운 MAVLink 메시지 생성하기

## 내부 프로토콜


## 패킷 구성
 ![](http://qgroundcontrol.org/_media/mavlink/mavlink-packet.png?w=400&tok=46696c)

| Byte Index | 내용           | 값  | 설명 |
| ------------- |:-------------:| -----:| -----:|
| 0      | 패킷 시작 sign | v1.0: 0xFE (v.09: 0x55) | 새 패킷의 시작을 표시 |
| 1      | 페이로드 길이      |  0-255 | 다음 페이로드의 길이 표시 |
| 2 | 패킷 순서      | 0-255   | 각 컴포넌트에서 전송시 순서 값을 증가. 패킷 손실 방지 |
| 3| 시스템 ID | 1-255 | 전송 시스템의 ID. 동일 네트워크 상의 비행체 식별 |
| 4 | 컴포넌트 ID | 0-255 | 전송 시스템의 ID. 동일 시스템 상의 컴포넌트 식별 |
| 5 | 메시지 ID | 0-255 | 메시지의 ID. id는 페이로드의 '의미'로 어떻게 디코딩해야 하는지 방법 정의 |
| 6 (n+6) | 데이터 | (0-255) bytes | 메시지 id에 따른 메시지 데이터 |
| (n+7) ~ (n+8) | 체크섬(low, high byte) | ITU X.25/SAE AS-4 hash로 패키 시작 sign을 제외하므로 1..(n+6)가 해당.  |

## 지원 data 타입
 * char - Characters / strings
 * uint8_t - Unsigned 8 bit
 * int8_t - Signed 8 bit
 * uint16_t - Unsigned 16 bit
 * int16_t - Signed 16 bit
 * uint32_t - Unsigned 32 bit
 * int32_t - Signed 32 bit
 * uint64_t - Unsigned 64 bit
 * int64_t - Signed 64 bit
 * float - IEEE 754 single precision floating point number
 * double - IEEE 754 double precision floating point number
 * uint8_t_mavlink_version - Unsigned 8 bit 필드는 자동으로 현재 MAVLink 버전으로 채움.

## MAVLink version 2 핸드쉐이크 방식
![](https://subak.io/wp-content/uploads/2018/04/handshake.png)
