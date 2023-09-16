## Introduction
### Presentation
RekT is a pub/sub based protocole made to improve performance of large-scale multiplayer gamer and save ressource (Green-computing and Money). This wiki page describe how the protocol works in every situations and how to use it.

### Terminology
The keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14 [RFC2119] [RFC8174]](https://www.rfc-editor.org/info/bcp14) when, and only when, they appear in all capitals, as shown here.

### Definition
* Pub/Sub: paradigm of communication where N clients can subscribe to a topic and M clients can publish to this topic. Each subscriber will receive the data sent. 
* Topic: A specific subject that can be used by publishers to exchange data and which need to be subscribed/unsubscribed
* Object: Grouping of topics with a single ID across the whole network. Useful to sub/unsub to a group of topics in one request.
* Broker: The central entity allowing everybody to communicate in a client/server mode. It's where clients subscribe and publish data and where all the object/topic/services management occurs. 
* Client: Each peer connected to the broker.
* Datagram: Normalised request encapsulated in one network tram to exchange data between two peer.

## Protocole
### Encoding
Every datagram MUST be encoded in **little-endian**. _It’s a major architecture even for network equipment._
### Datagram type
Every datagram sent MUST start with a byte like this to describe the datagram type: 

     | 0 -------- 8 |
     |   DTG TYPE   |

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
    <td>SHUTDOWN</td>
    <td>0xFF</td>
    <td>Sent when a peer (client or server) end a connection.</td>
  </tr>
  <tr>
    <td>OPEN_STREAM</td>
    <td>0xF2</td>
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
    <td>Empty datagram sent as a life signal to keep the connection alive.</td>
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
    <td>A request concerning a topic (subscription, creation, ...).</td>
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
    <td>A request concerning a object (subscription, creation, ...).</td>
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

Here is a litle description of the datagram code meaning : 
| Prefix | Source of the datagram |
| :-----:|:----------------------:|
| 0x0X 0x1X 0x2X | SERVER |
| 0x3X 0x4X 0x5X | CLIENT |
| 0x6X 0x7X 0x8X | BOTH |
| 0xFX | LIFECYCLE request |

### Datagram flag
When the datagram need to embed flags it MUST be right after the DTG_TYPE in a byte like this : 

     | 0 --------- 8 ------ 16 |
     |   DTG_TYPE  |   FLAG    |

### Payload size
When the datagram embed a payload with a size that can't be precalculated the datagram MUST contain a SIZE section of two bytes long. This section MUST be right after the FLAG section or after the DTG_TYPE section if there is no FLAG. e.g. : 

     | 0 --------- 8 --------- 16 -------------------- 32 |
     |   DTG_TYPE  |    FLAG    |          SIZE           |
 Or
   
     | 0 --------- 8 ------------------- 24 |
     |   DTG_TYPE  |         SIZE           |

