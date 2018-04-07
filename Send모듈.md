## 시작 모듈
 * 불필요한 모듈 실행시키지 않기
 * 

## 전송 주기
 * polling
 * timer

module에서 사용하는 가장 일반적인 방법으로 시도하기.

***

imu 센서 부분과 일반 모듈 부분의 구현 방법이 다르다. 어떤 방식을 사용할 것인가?

***

* include 추가
   * #include <uORB/topics/Xxxx.h>
* pub 핸들
   * orb_advert_t actuator_pub = orb_advertise(ORB_ID_VEHICLE_ATTITUDE_CONTROLS, &actuators);
* publish 하기
   * orb_publish(ORB_ID_VEHICLE_ATTITUDE_CONTROLS, actuator_pub, &actuators);


## MSG
 * msg 구성
   * seq id
      * 1000000
   * hrt
      * 시간 얻어 오는 방법
## MSG
 * msg 구성
   * seq id
      * 1000000
   * hrt
      * 시간 얻어 오는 방법

## timer
  * task spawn
  * polling