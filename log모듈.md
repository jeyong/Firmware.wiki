## main
  * 생성하는 부분
  * 실행 주기
    * 일정 주기?
    * buffer가 다 차는 경우?
  * 하나의 topic만 던질 예정인데 이를 저장하도록 처리하기
    * 주기로 저장할지
    * buffer가 차면 저장할지
## 조장한 log 확인 방법
  * 빠진 것을 쉽게 찾는 방법은?

## 환경설정
 * https://github.com/PX4/pyulog 설치
 * sd카드
   * > /etc/logging/logger_topics.txt
      * speedchecker_info, 0
 * log 파일 -> 빼내기
   * QGC로도 가능
   * 위치 : /log/sess00x/log00x.ulog
   * PC로 다운받기
   * ulog_info 로 확인하기
   * cvs 파일로 변환 후 확인하기  
     * > ulog2csv /log/sess00x/log00x.ulog

## log모듈 실행
 * > logger start -e -t