## 빌드 방법
 * Build
```bash
> git clone https://github.com/jeyong/Firmware`
> git checkout subak_speedcheck`
> make px4fmu-v3_default`
```

## Log 테스트
 * 환경설정
   * Param 설정
     * SYS_LOGGER : 1
     * > param set SYS_LOGGER 1
 * Log 모듈 동작 조건
   * arming시 자동으로 Log가 시작
   * 테스트를 위해서는 강제로 log가 시작되도록 해야만 함.
 * Log 강제 시작시키기 - PX4 Console
```bash
> logger on
```


## 링크
[[로깅]]
