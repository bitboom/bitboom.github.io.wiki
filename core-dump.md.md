## [코어 덤프](https://ko.wikipedia.org/wiki/%EC%BD%94%EC%96%B4_%EB%8D%A4%ED%94%84)
- 프로그램이 특정 시점에 작업 중이던 메모리 상태를 기록한 것
- 보통 프로그램이 비정상적으로 종료했을 때 만들어짐
- 코어 덤프는 프로그램 오류 진단과 디버깅에 사용
  -  프로그램 카운터, 스택 포인터 등 CPU 레지스터나, 메모리 관리 정보 ...

### Linux [core file](https://man7.org/linux/man-pages/man5/core.5.html)

### How to gen?
- 프로세스(태스크)가 SIGSEGV로 인한 비정상 종료 때 Terminate관련 [sigaction](https://man7.org/linux/man-pages/man2/sigaction.2.html) 호출
- Coredump가 활성화 되었을때는 Terminate 대신 Dump 관련 핸들러를 호출하여, 관련 내용 Tracing, Logging