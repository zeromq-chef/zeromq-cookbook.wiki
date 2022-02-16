> [[HOME]](https://github.com/zeromq-chef/zeromq-cookbook/wiki/home)  

# 3 Advanced Request Reply Patterns

2장에서 우리는 매번 ØMQ새로운 측면을 탐구하면서 작은 응용프로그램들을 개발하여 기본적인 ØMQ를 사용해 봤습니다.  
우리는 이 장에서 ØMQ's core request-reply pattern의 최고로 진보된 pattern을 탐구함으로써 이 접근을 계속할 것입니다.  

본 장의 내용:

* request-reply에 대한 메시지 envelop을 생성하고 사용하는 방법
* REQ, REP, DEALER, ROUTER 소켓들을 사용하는 방법
* ID를 사용하여 수동으로 reply 주소를 설정하는 방법
* 사용자 임의의 분산형 라우팅을 수행하는 방법
* 가장 최근에 사용된 라우팅을 수행하는 방법
* 상위 수준의 메시지 class를 구축하는 방법
* 기초적인 request-reply broker를 구축하는 방법
* 소켓들을 위한 좋은 이름을 선택하는 방법
* Clients와 workers의 클러스터를 테스트하는 방법
* request-reply 클러스터의 확장 가능한 클라우드를 구축하는 방법
* 모니터링 스레드를 위한 pipeline 소켓들을 사용하는 방법