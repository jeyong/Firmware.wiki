# Ulog
ULog는 로깅 시스템 데이터에 사용하는 파일 포맷이다.
포맷과 메시지 타입을을 포함하고 있으며 이런 형태를 self-describing라고 한다.

연결된 센서에서 들어오는 장치 입력, cpu나 attitude와 같은 내부 상태, 디버깅에 사용하는 printf 로그 메시지에 사용한다.
바이너리 타입으로 Little Endian을 사용한다.


## Data Types



파일 구조
3개의 섹션으로 구성되어 있다.
그림 : 
|  Header |
| Definition |
| Data |


## Header 섹션
Header는 16 bytes로 고정 길이를 가진다.

Definition 섹션
가변길이로 버전 정보, 포맷 정의, 파라미터 값을 포함하고 있다.
Definition과 Data 섹션은 메시지의 스트림으로 구성되어 있다. 
각각은 다음과 같은 헤더로 시작한다.

struct message_header_s {
    uint16_t msg_size;
    uint8_t msg_type;
};


'B', 'F', 'I', 'M', 'P'

## Data 섹션
'A', 'R', 'D', 'L', 'S', 'O', 'I', 'M', 'P'

## 파싱을 위한 요구조건
 ULog 파서는 반드시 다음 요구사항을 따른다
  * unknown 메시지는 무시
  * future/unknown 파일 포맷 버전은 파싱하고 경고를 출력
  * unknown incompatibility bit set을 포함하는 로그의 경우 파싱되지 않도록
  * 파서는 메시지 중간에 갑자기 종료되는 로그더라도 정상적으로 처리할 수 있어야 하고 메시지가 제대로 종료되지 않는 경우는 버린다.
  * appended data의 경우 파서가 Data 섹션이 있다고 예상할 수 있다.