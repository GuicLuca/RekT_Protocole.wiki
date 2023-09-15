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

<style type="text/css">
.tg
{
border-collapse:collapse;
border-spacing:0;
}
.tg td
{
border-color:black;
border-style:solid;
border-width:1px;
overflow:hidden;
padding:8px 20px;
word-break:normal;
}
.tg th
{
border-color:black;
border-style:solid;
border-width:1px;
font-weight:normal;
overflow:hidden;
padding:8px 20px;
word-break:normal;
}
.tg th, .tg td
{
border-color:inherit;
text-align:center;
vertical-align:top;
}
</style>
<table class="tg">
<thead>
  <tr>
    <th class="tg-c3ow">Type</th>
    <th class="tg-c3ow">Code</th>
    <th class="tg-c3ow">Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-c3ow" colspan="3">Lifecycle</td>
  </tr>
  <tr>
    <td class="tg-c3ow">CONNECT</td>
    <td class="tg-c3ow">0xF0</td>
    <td class="tg-c3ow">Sent to start a new connection</td>
  </tr>
  <tr>
    <td class="tg-c3ow">CONNECT_ACK</td>
    <td class="tg-c3ow">0xF1</td>
    <td class="tg-c3ow">Acknowledgement of a connection</td>
  </tr>
</tbody>
</table>


