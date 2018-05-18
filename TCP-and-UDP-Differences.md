**Main Characterises of TCP**
1. TCP is reliable  – This means it guarantees the delivery packets uncorrupted. This is all done by controlling the session with flow control, error detection, congestion control and re-transmission of lost packets.
2. TCP is a connection orientated protocol – This means a connection or socket must first be established before data can flow. Data travels both ways.
3.TCP  is ordered – TCP uses sequence numbers to ensure that packets are re-constructed in the correct order.
4.TCP is slower than UDP – Because TCP does all the above there is additional overhead needed and processing time which makes TCP slower than UDP.

**Main Characteristics of UDP**
1. UDP is unreliable – UDP does not guarantee delivery of packets. There is no error detection, flow control or re-transmission of lost packets. It just sends them and doesn’t care whether they arrive or not.

2.UDP is a connection-less protocol –  Data is just sent and no socket needs to be established first. Data can flow one way (as in a radio broadcast) or both ways (a 2 way phone call). It also allows you to traverse some NAT devices without using port forwarding using a technique called UDP hole punching.

3.UDP is  not ordered – UDP does not use sequence numbers therefore it cannot guarantee that they will reconstructed in the right order.

4.UDP is fast – Because UDP doesn’t have the additional overhead as TCP it is a faster protocol ideal for streaming.