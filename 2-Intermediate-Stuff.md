> [[HOME]](https://github.com/zeromq-chef/zeromq-cookbook/wiki/home)  

# Intermediate Stuff
1장에서는 ØMQ의 주요 패턴(request-reply, publish-subscribe, and pipeline)에 대한 기본 예제와 소개를 했습니다. 이번 장에서는 손을 좀 놀려 볼 것이며 실제 프로그램에서 이들 도구를 사용하는 방법을 배우기 시작할 것입니다.  

본 장에서 다룰 내용 :  
  - ØMQ를 생성하고 작동하는 방법.  
  - 소켓에 메시지를 송/수신하는 방법.  
  - ØMQ 비동기 I/O모듈을 만드는 방법.  
  - 한 thread에서 멀티 소켓을 조작하는 방법.  
  - 치명적이거나 비 치명적인 에러를 적절하게 처리하는 방법.  
  - ‘Ctrl-C’와 같은 interrupt signals를 처리하는 방법  
  - MQ 어플리케이션을 정상적으로 종료하는 방법  
  - MQ 어플리케이션의 메모리 누수를 확인하는 방법  
  - 다중(multipart) 메시지를 송/수신하는 방법  
  - 네트워크를 통해 메시지를 전달하는 방법  
  - 간단한 메시지 대기열 브로거(broker)를 만드는(build) 방법  
  - ØMQ와 함께 멀티 스레드 응용 프로그램을 작성하는 방법.  
  - 스레드 사이에 신호처리를 위해 ØMQ를 사용하는 방법.  
  - 네트워크 노드를 조율하기 위해 ØMQ를 사용하는 방법.  
  - 소켓 ID를 사용하여 내구성(durable) 있는 소켓을 만드는 방법.  
  - Pub-Sub 메시지를 생성하고 사용하는 방법  
  - 충돌에서 복구할 수 있는 내구성 있는 subscribers를 만드는 방법.  
  - 메모리 overflow를 방지하기 위해 high-water mark(HWM)를 사용하는 것  


# The Zen of Zero
ØMQ의 Ø는 모든 tradeoffs에 관한 것입니다. 한편으로 이 이상한 이름은 구글과 트위터에 ØMQ의 게재 빈도를 감소하고 다른 한편으로는, 일부 덴마크 민족이나 사용할 만한 "ØMG røtfl"같은 사용을 귀찮아 합니다. Ø는 쉽게 찾을 수 있는 zero가 아니며, "Rødgrød med Fløde!" 이 “당신 이웃이 Grendel의 직접적인 후예 일 수 있다”라는 의미를 뜻한다는 것은 분명한 모욕입니다. 공정 거래 처럼 보입니다.  

원래 ØMQ의 zero는 “zero broker”와 “zero latency” 를 의미 하였습니다. 한편으로는, 다른 목표를 충당해 왔습니다.: zero administration, zero cost, zero waste. 더 일반적으로 “zero”는 프로젝트에서 퍼진 최소주의 문화를 말합니다. 우리는 새로운 기능을 발표하기 보다는 복잡성을 제거하는데 힘을 집중합니다.  