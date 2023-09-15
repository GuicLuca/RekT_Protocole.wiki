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
### Norms
#### Encoding
Every datagram MUST be encoded in little-endian. _It’s a major architecture even for network equipment._
#### Datagram type
Every datagram sent MUST start with a byte like this to describe the datagram type: 
| 0 ------- 8 |
| :---------: |
|  DTG TYPE   |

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
    <td>HEARTBEAT</td>
    <td>0x01</td>
    <td>Empty datagram sent as a life signal to keep the connection alive</td>
  </tr>
</tbody>
</table>
