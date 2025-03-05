<a name="top"></a>
## Introduction
### Presentation
RekT is a Pub/Sub-based protocol made to improve performance of large-scale multiplayer gamer and save resources (Green-computing and Money). This wiki page describes how the protocol works in every situation and how to use it.

**[⬆ Back to Top](#top)**

### Terminology
The keywords “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “NOT RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in [BCP 14 [RFC2119] [RFC8174]](https://www.rfc-editor.org/info/bcp14) when, and only when, they appear in all capitals, as shown here.

**[⬆ Back to Top](#top)**

### Definition
* Pub/Sub: paradigm of communication where N clients can subscribe to a topic and M clients can publish to this topic. Each subscriber will receive the data sent. 
* Topic: A specific subject that can be used by publishers to exchange data and which need to be subscribed/unsubscribed
* Object: Grouping of topics with a single ID across the whole network. Useful to sub/unsub to a group of topics in one request.
* Broker: The central entity allowing everybody to communicate in a client/server mode. It's where clients subscribe and publish data and where all the object/topic/services management occurs. 
* Client: Each peer connected to the broker.
* Datagram: Normalized request encapsulated in one network tram to exchange data between two peers.
* Life-signal: Any datagram received from a remote peer showing the connection is still alive.

**[⬆ Back to Top](#top)**

## Protocol norms
### Encoding
Every datagram MUST be encoded in **little-endian**. _It’s a major architecture even for network equipment._
### Datagram type
Every datagram sent MUST start with one byte to describe the datagram type: 

     0 ---------- 8
     |  DTG TYPE  |

Every datagram type are described in the following table:

<table>
<thead>
  <tr>
    <th>Type</th>
    <th>Code</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <th colspan="3">Lifecycle</th>
  </tr>
  <tr>
    <td>CONNECT</td>
    <td>0xF0</td>
    <td>Sent to start a new connection.</td>
  </tr>
  <tr>
    <td>CONNECT_ACK</td>
    <td>0xF1</td>
    <td>Acknowledgement of a new connection.</td>
  </tr>
  <tr>
    <td>CONNECT_NACK</td>
    <td>0xF2</td>
    <td>Acknowledgement of a new connection when the connection failed.</td>
  </tr>
  <tr>
    <td>SHUTDOWN</td>
    <td>0xFF</td>
    <td>Sent when a peer (client or server) end a connection.</td>
  </tr>
  <tr>
    <td>OPEN_STREAM</td>
    <td>0xFA</td>
    <td>An empty datagram sent to open a new stream.</td>
  </tr>
  <tr>
    <th colspan="3"> Connection check </th>
  </tr>
  <tr>
    <td>SERVER_STATUS</td>
    <td>0x30</td>
    <td>Anyone want to get the server status.</td>
  </tr>
  <tr>
    <td>SERVER_STATUS_ACK</td>
    <td>0x00</td>
    <td>Answer of a server-status request.</td>
  </tr>
  <tr>
    <td>HEARTBEAT</td>
    <td>0x60</td>
    <td>Empty datagram sent as a life-signal to keep the connection alive.</td>
  </tr>
  <tr>
    <td>HEARTBEAT_REQUEST</td>
    <td>0x61</td>
    <td>A peer requesting heartbeat from the other peer.</td>
  </tr>
  <tr>
    <td>PING</td>
    <td>0x62</td>
    <td>A peer requesting latency measurement.</td>
  </tr>
  <tr>
    <td>PONG</td>
    <td>0x72</td>
    <td>A peer is answering a ping request.</td>
  </tr>
  <tr>
    <th colspan="3">Data subscription/transfer</th>
  </tr>
  <tr>
    <td>TOPIC_REQUEST</td>
    <td>0x45</td>
    <td>A request concerning a topic (subscription or unsubscription).</td>
  </tr>
  <tr>
    <td>TOPIC_REQUEST_ACK</td>
    <td>0x05</td>
    <td>A positive response to a topic_request coming from the broker.</td>
  </tr>
  <tr>
    <td>TOPIC_REQUEST_NACK</td>
    <td>0x15</td>
    <td>A negative response to a topic_request coming from the broker.</td>
  </tr>
  <tr>
    <td>OBJECT_REQUEST</td>
    <td>0x48</td>
    <td>A request concerning an object (subscription, creation, …).</td>
  </tr>
  <tr>
    <td>OBJECT_REQUEST_ACK</td>
    <td>0x08</td>
    <td>A positive response to an object_request coming from the broker.</td>
  </tr>
  <tr>
    <td>OBJECT_REQUEST_NACK</td>
    <td>0x18</td>
    <td>A negative response to an object_request coming from the broker.</td>
  </tr>
  <tr>
    <td>DATA</td>
    <td>0x42</td>
    <td>A datagram containing information published on a topic or to a service</td>
  </tr>
</tbody>
</table>

Here is a little description of the datagram code meaning : 
| Prefix | Source of the datagram |
| :-----:|:----------------------:|
| 0x0X 0x1X 0x2X | SERVER |
| 0x3X 0x4X 0x5X | CLIENT |
| 0x6X 0x7X 0x8X | BOTH |
| 0xFX | LIFECYCLE request |

**[⬆ Back to Top](#top)**

### Payload size
When the datagram embed a payload with a size that can't be precalculated, the datagram MUST contain a SIZE section of two bytes long. This section MUST be right after the DTG_TYPE section. e.g.,  

     0 ----------- 8 ---------------- 24 ----------- 32
     |   DTG_TYPE  |       SIZE       |     FLAG    |
 Or
   
     0 ----------- 8 ----------------- 24 
     |   DTG_TYPE  |      SIZE         |




**[⬆ Back to Top](#top)**

### Datagram flag
When the datagram needs to embed flags, it MUST be right after the SIZE or the DTG_TYPE if there is no SIZE in a byte. e.g., 

     0 ----------- 8 ---------------- 24 ----------- 32
     |   DTG_TYPE  |       SIZE       |     FLAG    |
 Or

     0 ------------ 8 ------------- 16
     |   DTG_TYPE   |      FLAG     |

The whole datagram MUST never be longer than 1500 bytes, then ensure the payload length doesn't break the rule before sending it. If your datagram is longer than 1500 bytes, it will be split by the network and the broker will no longer be able to handle it properly.

**[⬆ Back to Top](#top)**


## Datagrams and usage
### Server status
The SERVER_STATUS request is used to know the current state of the broker. This request does not require the peer to be connected, so everyone can ask for the server status. The request MUST have the correct flag set and an empty payload. The broker will acknowledge the request with a SERVER_STATUS_ACK datagram : 

     // SERVER_STATUS request
     0 ---------- 8 ------------------------ 72
     |  DTG_TYPE  |  number_connected_player  |

If the broker doesn't answer the original request after 300ms, consider the broker unreachable/down.

**[⬆ Back to Top](#top)**

### Lifecycle
A connection represents a one-to-one relationship between a peer and a broker. It MUST start with CONNECT and be acquitted with CONNECT_ACK:

     // CONNECT request
     0 ---------- 8
     |  DTG_TYPE  |

     // CONNECT_ACK request
     0 ---------- 8 ----------------------------- 72 ----------------- 88
     |  DTG_TYPE  |            PEER_ID            |   HEARTBEAT_PERIOD  |

In case of failure, the CONNECT can be acquitted with a CONNECT_NACK, which contain a payload containing an error message :
    
     // CONNECT_NACK request
     0 ----------- 8 ------------------ 24 ----------------- 24+size
     |   DTG_TYPE  |         SIZE        |         PAYLOAD      |       

Once started, the connection MUST be kept alive by sending life-signals to each other, and SHOULD be gracefully closed. This lifecycle MUST be respected.

![Start-connection-workflow](https://github.com/GuicLuca/RekT_Protocole/assets/96958452/c8be5e11-5405-4954-a818-90489aac4b7c)

To maintain a connection over the network, the CONNECT_ACK MUST contain a HEARTBEAT_PERIOD. The client MUST send a life-signal at least each HEARTBEAT_PERIOD. The broker MUST answer every HEARTBEAT request by another HEARTBEAT packet to the client. If a remote peer (Client or Server) does not send a life-signal after 2 HEARTBEAT_PERIOD, the peer MUST send a HEARTBEAT_REQUEST to the remote peer, which MUST respond within 2 HEARTBEAT_PERIOD before it is disconnected.

![Heartbeat-workflow](https://github.com/GuicLuca/RekT_Protocole/assets/96958452/e76814a9-6947-4aaa-9401-7fa865c86da4)

The connection SHOULD be ended by a graceful shutdown. To do so, the side deciding to shut down its side MUST send a SHUTDOWN packet before shutting down its side of the connection. The shutdown request MUST be corresponding to the following schema:

     // SHUTDOWN request
     0 ------------ 8 ------------ 16
     |   DTG_TYPE   |     FLAG     |

In the SHUTDOWN datagram the flag represents the reason for the end of the connection. All possible reasons are listed in the following table: 

| Reason | FLAG | DESCRIPTION |
| :----: | :--: | :---------: |
| Application shutdown | 0x00 | The distant application is closing |
| Time out | 0x01 | The distant application didn't answer the HEARTBEAT_REQUEST |

Once a connection is established, it is tracked by a status on the server side :

| Status | Code | Description | Permissions | 
| :-----: | :---: | :-----------------------------: | :-----------------------: |
| Connecting | 0x00 | The client has established a QUICK connection but did not achieve the RekT Handshake | Can send CONNECT request, SERVER_STATUS request and PING/PONG request |
| Connected | 0x01| The client has done all the connections' setup and has a good heartbeat rate. | Can send any REQUEST to the server |
| Spurious | 0xF1 | The client has done all the connections' setup, but he didn't send heartbeat as described in the section above. | Same as Connected |
| Disconnecting | 0xFF | The client is currently being disconnected from the server | Can send nothing. |

**[⬆ Back to Top](#top)**

### Latency measurement
Either side can receive a PING datagram at any time and SHOULD respond immediately with a PONG datagram. This communication MUST be over the unreliable channel and the payload MUST follow the format:

     // PING & PONG request
     0 ------------ 8 ------------ 16
     |   DTG_TYPE   |   PING_ID    |

When a PONG datagram is received, the distant application MUST compute the time between the start of the PING and the reception of the PONG and divide this time by 2 to obtain the latency. The PING_ID allows PONG to respond to the right ping.

**[⬆ Back to Top](#top)**

### Topics
#### Topic request
TOPIC_REQUEST messages from the client to the broker MUST be sent on the reliable stream and MUST respect the following payload :

     // TOPIC_REQUEST request
     0 ------------ 8 -------- 16--------------------- 80
     |   DTG_TYPE   |   FLAG   |        TOPIC ID       |

For TOPIC_REQUEST datagram, flag represent the requested topic action and are listed in the following table: 
| Topic action | CODE |
| :---: | :---: |
| Subscribe | 0x00 |
| Unsubscribe | 0xFF |

<a name="tr-acknowledgement"></a>
#### Topic request acknowledgement
After all topic requests, the broker MUST send a TOPIC_REQUEST_ACK message on the reliable stream. This message MUST respect the following payload :

     // TOPIC_REQUEST_ACK request
     0 ------------ 8 -------- 16 -------------------- 80
     |   DG_TYPE    |   FLAG   |        TOPIC_ID       |

The FLAG section represents the state of the requested action. All possible states are listed in the following table:
| Topic action state | CODE |
| :---: | :---: |
| Subscription successful | 0x00 |
| Subscription failed | 0x0F |
| Unsubscription successful | 0xF0 |
| Unsubscription failed | 0xFF |

The TOPIC_ID section should be the same ID as the TOPIC_REQUEST topic ID.

**[⬆ Back to Top](#top)**

#### Topic subscription
To subscribe to a topic, a peer MUST send a TOPIC_REQUEST, described earlier, with the “Topic Subscription” flag set up accordingly. The TOPIC_REQUEST packet MUST contain the ID of the targeted topic. 

The topic identifier CAN be not created yet on the server side. In this case, the peer MUST be subscribed to this non-existent topic and when the topic will be created, the peer MUST be considered already subscribed.

If more than `18,446,744,073,709,551,615` (MAX of uint_64) clients are subscribed, the topic will be considered at full capacity and MUST not accept more subscriptions.

The broker MUST send an TOPIC_REQUEST_ACK message with correct flags setup (subscription request and success or failure of the subscription).

If the subscription was successful, the datagram MUST be empty as described in the [Topic request acknowledgement](#tr-acknowledgement) section.

If the subscription was not successful, the datagram MUST contain a payload like this :

     // TOPIC_REQUEST_NACK request
     0 ---------- 8 -------------- 24 -------- 32 ------------------ 96 -------------------- 96+size
     |  DTG_TYPE  |      SIZE      |    FLAG   |       TOPIC_ID      |         PAYLOAD          |

The payload SHOULD contain the description of the reason of the failure.

**[⬆ Back to Top](#top)**

#### Topic unsubscription
To unsubscribe from a topic, a peer MUST send a TOPIC_REQUEST message described earlier with the “Topic Unsubscription” flag set up accordingly. The topic identifier CAN be not created yet, but in any case the peer MUST already be subscribed to the specific topic. The broker MUST send an TOPIC_REQUEST_ACK message with correct flags setup (unsubscription request and success or failure of the subscription).

If the last client subscribed to the topic unsubscribes, the Broker MUST delete the topic.

If the unsubscription was successful, the datagram MUST be empty as described in the [Topic request acknowledgement](#tr-acknowledgement) section.

If the unsubscription was not successful, the payload MUST be :

     // TOPIC_REQUEST_NACK request
     0 ---------- 8 -------------- 24 -------- 32 ------------------ 96 -------------------- 96+size
     |  DTG_TYPE  |      SIZE       |    FLAG   |       TOPIC_ID      |         PAYLOAD          |

**[⬆ Back to Top](#top)**

### Object 
Objects are groups of topics represented by a unique ID across the network. They are used for convenience and to reduce the amount of topic request on the broker. The Object identifier is an uint_64 with a mask like this:

     // Object id structure
     0 ---- 1 --------------------------------------- 64
     | MASK |                 ID                       |

The mask represents the source of the object identifier, and all possible masks are listed in the following table.
| MASK | SOURCE |
| :--: | :---: |
| 0 | Temporary |
| 1 | Broker generated |

**[⬆ Back to Top](#top)**

#### Object request
To interact with an object, a peer needs to send an OBJECT_REQUEST datagram to the broker, and it MUST be sent on the reliable stream. This is the FLAG section that gives the targeted action to do on the object. The full datagram must respect the following schema:

     // OBJECT_REQUEST request
     0 ---------- 8 -------------- 24 -------- 32 ------------------ 96 -------------------- 96+size
     |  DTG_TYPE  |      SIZE       |    FLAG   |      OBJECT_ID      |         PAYLOAD          |

Here is the full list of flags:
| CODE | ACTION |
| :--: | :----: |
| 0x01 | Create |
| 0x02 | Update |
| 0x04 | Delete |
| 0x08 | Subscribe |
| 0x10 | Unsubscribe |

**[⬆ Back to Top](#top)**

#### Object creation
To create a new object a client MUST send an OBJECT_REQUEST with an ID of type TEMPORARY, else the broker MUST answer with an OBJECT_REQUEST_NACK. When a pear creates an object, he will subscribe to it automatically. The payload of the request MUST be a list of TOPIC_ID that will be the object.

If the ID sent is TEMPORARY, the broker will replace it by a new, definitive one with the BROKER_GENERATED prefix.

**[⬆ Back to Top](#top)**

#### Object subscription
To subscribe to an object, a peer MUST send an OBJECT_REQUEST to the broker with the flag set up accordingly. The OBJECT_REQUEST packet MUST have no payload. The object identifier MUST be a BROKER_GENERATED one and should exist. Else, the request will be answered by an OBJECT_REQUEST_NACK.

**[⬆ Back to Top](#top)**

#### Object modification
When a pear wants to update an object, he MUST send an OBJECT_REQUEST with the flag set to UPDATE. The request MUST contain, in the section PAYLOAD, the new list of topic IDs that will contain the object. When received, the broker will ensure the object ID is BROKER_GENERATED before computing differences between the current list and the new one. Every subscriber of this object will be unsubscribed from every removed topic and subscribed to new ones. Each subscriber and the peer which updates the object will receive a notification embedded in an OBJECT_REQUEST_ACK.

**[⬆ Back to Top](#top)**

#### Object unsubscription
To unsubscribe from an object, a client MUST send an OBJECT_REQUEST datagram described earlier with the “Object request” section flag set up accordingly. The OBJECT_REQUEST packet MUST have no payload. The object identifier MUST be a BROKER_GENERATED one. The broker MUST send an OBJECT_REQUEST_ACK message with correct flags setup (unsubscription request and success or failure of the unsubscription). If the last client subscribed to the topic unsubscribes, the Broken MUST delete the topic.

**[⬆ Back to Top](#top)**

#### Object deletion
When a client wants to delete an object, he MUST send an OBJECT_REQUEST with the flag set to DELETE. The request payload MUST be empty. When received, the broker will ensure the object ID is BROKER_GENERATED. Every subscriber of this object will be unsubscribed from every topic. Each subscriber and the pear which has deleted the object will receive a notification embedded in an OBJECT_REQUEST_ACK. Only the pear which is at the origin of the deletion will get the flag set to DELETE, all other affected clients will receive the flag UNSUBSCRIBE.

**[⬆ Back to Top](#top)**

#### Object request acknowledgement
After all topic requests, the broker MUST send an OBJECT_REQUEST_ACK (or NACK) message on the reliable stream. This message MUST respect the following schema:

     // OBJECT_REQUEST_ACK request                | only if flag = create |
     0 ------------ 8 -------- 16 --------------- 80 ------------------- 144
     |   DTG_TYPE   |   FLAG   |    OBJECT_ID     |    FINAL_OBJECT_ID    |


The FINAL_OBJECT_ID needs to be filled only with the CREATE flag because OBJECT_ID is a user-generated or temporary ID and FINAL_OBJECT_ID is the definitive broker generated one. For every other flag, the FINAL_OBJECT_ID section needs to be EMPTY.

The FLAG section is bitfield of one byte long. The bitfield MUST respect the following logic :

     XXXA UDMC
     Each bit should be set to 1 for `true` or 0 for `false`
     X : unused bit

     For the following bits, only one can be set to true at once
     A : Subscribe request
     U : Unsubscribe request
     D : Delete request
     M : Update request
     C : Create request

For unsuccessful request, the broker will answer it with a OBJECT_REQUEST_NACK following this schema:
     
     // OBJECT_REQUEST_NACK request 
     0 ---------- 8 -------------- 24 --------- 32 ------------------ 96 -------------------- 96+size
     |  DTG_TYPE  |      SIZE       |    FLAG   |      OBJECT_ID      |         PAYLOAD          |

The PAYLOAD section SHOULD contain a message about the reason of the error. 

**[⬆ Back to Top](#top)**

### Send data
To send data on a topic, a peer MUST embed a payload in a DATA datagram to the broker, like the following one :

     // DATA_REQUEST request
     0 --------- 8 -------- 24 -------------- 56 ---------------------- 120 --------------------------120+size
     |  DTG_TYPE |    Size   | Sequence_number |         TOPIC_ID        |           Payload            |

The sequence_number is here to prevent the broker from sharing outdated data. If a datagram with a sequence number lower than the previous one is received, then the datagram will be dropped.

**[⬆ Back to Top](#top)**