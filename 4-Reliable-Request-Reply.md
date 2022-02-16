> [[HOME]](https://github.com/zeromq-chef/zeromq-cookbook/wiki/home)  

# 4 Reliable Request Reply

3장에서 우리는 개발된 샘플을 통하여 ØMQ의 request-reply 패턴의 장점을 보았습니다.  
이장에서는 신뢰성에 대한 일반적인 질문을 보고 ØMQ의 request-reply패턴의 핵심인 신뢰메시징(reliability messaging) 패턴들을 만들어 보겠습니다.  

이장에서 여러분이 ØMQ아키텍쳐를 디자인하는데 도움을 주는 재사용 모델인 user-space 패턴에 초점을 두고 있습니다. :  

- The Lazy Pirate pattern: reliable request reply from the client side.
- The Simple Pirate pattern: reliable request-reply using a LRU queue.
- The Paranoid Pirate pattern: reliable request-reply with heartbeating.
- The Majordomo pattern: service-oriented reliable queuing.
- The Titanic pattern: disk-based / disconnected reliable queuing.
- The Binary Star pattern: primary-backup server failover.
- The Freelance pattern: brokerless reliable request-reply.