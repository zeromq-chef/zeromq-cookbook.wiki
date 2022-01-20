-----
# Cookbook  

## PartI. Learning to Work with 0MQ  

[Chapter 1. Basics](1-Basics)  
  * [1.1 Hello World (REQ-REP pattern)](1.1-Hello-World-(REQ-REP))  
  * [1.2 A Minor Note on Strings](1.2-A-Minor-Note-on-Strings)  
  * [1.3 Getting the Message Out](1.3-Getting-the-Message-Out)  
  * [1.4 Divide and Conquer](1.4-Divide-and-Conquer)  
  * [1.5 Programming with ØMQ](1.5-Programming-with-ØMQ)  
    * [1.5.1 Getting the Context Right](1.5.1-Getting-the-Context-Right)  
    * [1.5.2 Making a Clean Exit](1.5.1-Making-a-Clean-Exit)  
  * [1.6 Why We Needed 0MQ](1.6-Why-We-Needed-0MQ)  
  * [1.7 Socket Scalability](1.7-Socket-Scalability)  
  * [1.8 Missing Message Problem Solver](1.8-Missing-Message-Problem-Solver)  
  * [1.9 Warning Unstable Paradigms](1.9-Warning-Unstable-Paradigms)  

[Chapter 2. Intermediate Stuff](2-Intermediate-Stuff)  
  * [2.1 The Socket API](2.1-The-Socket-API)  
    * [2.1.1 Plugging Sockets Into the Topology](2.1.1-Plugging-Sockets-Into-the-Topology)  
    * [2.1.2 Using sockets to Carry Data](2.1.2-Using-sockets-to-Carry-Data)  
    * [2.1.3 Unicast Transports](2.1.3-Unicast-Transports)  
    * [2.1.4 0MQ is Not a Neutral Carrier](2.1.4-0MQ-is-Not-a-Neutral-Carrier)  
    * [2.1.5 I/O Threads](2.1.5-I-O-Threads)  
  * [2.2 Core Messaging Patterns](2.2-Core-Messaging-Patterns)  
    * [2.2.1 High-level Messaging Patterns](2.2.1-High-level-Messaging-Patterns)  
    * [2.2.2 Working with Messages](2.2.2-Working-with-Messages)  
    * [2.2.3 Handling Multiple Sockets](2.2.3-Handling-Multiple-Sockets)  
    * [2.2.4 Multipart Messages](2.2.4-Multipart-Messages)  
    * [2.2.5 Intermediates and Devices](2.2.5-Intermediates-and-Devices)  
      * [2.2.5.1 A Publish Subscribe Proxy Server](2.2.5.1-A-Publish-Subscribe-Proxy-Server)  
      * [2.2.5.2 A Request Reply Broker](2.2.5.2-A-Request-Reply-Broker)  
      * [2.2.5.3 Built in Devices](2.2.5.3-Built-in-Devices)  
  * [2.3 Handling Errors and ETERM](2.3-Handling-Errors-and-ETERM)  
  * [2.4 Handling Interrupt Signals](2.4-Handling-Interrupt-Signals)  
  * [2.5 Detecting Memory Leaks](2.5-Detecting-Memory-Leaks)  
  * [2.6 Multithreading with 0MQ](2.6-Multithreading-with-0MQ)  
  * [2.7 Signaling between Threads](2.7-Signaling-between-Threads)  
  * [2.8 Node Coordination](2.8-Node-Coordination)  
  * [2.9 Zero Copy](2.9-Zero-Copy)  
  * [2.10 Transient vs Durable Sockets](2.10-Transient-vs-Durable-Sockets)  
  * [2.11 Pub-sub Message Envelopes](2.11-Pub-sub-Message-Envelopes)  
  * [2.12 (Semi-)Durable Subscribers and High-Water Marks](2.12-Durable-Subscribers-and-High-Water-Marks)  




## PartII. Software Engineering Using 0MQ  


-----
# API  
[zmq_ctx_new](API-zmq_ctx_new)  
[zmq_ctx_term](API-zmq_ctx_term) (deprecated: ~~[zmq_ctx_destroy](API-zmq_ctx_destroy)~~ )  
[zmq_ctx_shutdown](API-zmq_ctx_shutdown)  
[zmq_ctx_set](API-zmq_ctx_set)  
[zmq_ctx_get](API-zmq_ctx_get)  
[zmq_ctx_get_ext](API-zmq_ctx_get_ext)  
[zmq_ctx_set_ext](API-zmq_ctx_set_ext)  

[zmq_msg_init](API-zmq_msg_init)  
[zmq_msg_init_buffer](API-zmq_msg_init_buffer)    
[zmq_msg_init_data](API-zmq_msg_init_data)  
[zmq_msg_init_size](API-zmq_msg_init_size)  
[zmq_msg_recv](API-zmq_msg_init_size)  
[zmq_msg_send](API-zmq_msg_send)  
[zmq_socket](API-zmq_socket)  


-----
# 기타
[Build 환경 구축](00.01-빌드-환경-구축)  
[용어 정리](용어-정리)  
