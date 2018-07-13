In MACA, a wireless network node announces that it is going to send the data frame, informing the other nodes to remain silent. When a node intends to transmit the data frame, it communicates using a signal known as Request-To-Send (RTS) that includes the length of the data frame to transmit. If the recipient permits the transmission, it responds back to the sender with a signal known as Clear-To-Send (CTS), which includes the length of the data frame that it is about to receive.

In the meantime, the nodes that listen to the RTS signal must remain silent until the data is fully transmitted in order to avoid conflict with CTS. Collisions among RTS packets may still occur in MACA, but they are minimized using a randomized exponential back-off strategy, much like the one that is used in regular Carrier Sense Multiple Access (CSMA).

Although collisions can occur between RTS packets, MACA still has an edge over CSMA, provided that the RTS packets are substantially smaller compared to the data packets. If the RTS packets are significantly smaller, the collisions between RTS packets create less impact.
________________________________________________________________________________________________________________

_We address these problems by a algorithm known as Multiple access with Collision Avoidance (MACA). Sender and receiver exchange frames with each other before transmitting data.This informs all nearby nodes that a transmission is about to begin. Sender transmits Request to Send (RTS) frame to receiver . The receiver then replies with clear to send (CTS) frame back to the sender. Any node that receives CTS frame knows that it is close to receiver therefore cannot transmit a frame. Any node that receives RTS frame but not the CTS frame knows that is not close to receiver to interfere with it, So it is free to transmit data._

![csma-ca](https://github.com/shvmshukla/technical_articles/blob/master/csma-ca.png)

![csma-ca2](https://github.com/shvmshukla/technical_articles/blob/master/csma-ca1.png)

![csma3](https://github.com/shvmshukla/technical_articles/blob/master/csma%20ca2.png)