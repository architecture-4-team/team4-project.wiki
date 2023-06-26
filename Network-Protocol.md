## Conference call data flow
### Server - Client
- Login from client to server (3-way handshaking omitted) 
- Share conference call information from server to each client
  * each client IP
  * client port (video)
  * client port (audio)

### Client - Client
- Start connection directly between client through UDP? or same as Demo program
![](https://www.plantuml.com/plantuml/svg/dPHFh-8W5CNt_HHtEPDe9W8h5qRZB6QIoSJ4-RCcxTL7Gi47rEHz-uTOQfuFAsMZzNBk_N7mqBLrtBYkbTN9VujQdBXoi4TpHlEXj9K2bLiaQYHHeuaQgwf-2CnNFM89l_HHA6ZHMdv4-F9dk_lQoqYUZER9s3DPfRH3q7wzbyq6p_-vS48TuQ0DS2cXrkg01bMDK8VVGNSfAwoTqAf2rS1bNjBozgvTg8C6WwyTMbTTHLuUwSjup74_D3um-Ba3xaaxRLpOt3_He9vjkaRen4aMq4caByhfj9XEFz79P3ehfhF7T3f6VngdlMuH6fJyBSpmcxA-syHru1P-QEkcXIZSuy4BbmusGp8jlF0p1hUcvI6WYPZjmuJxR1kq9wqi1bU9V1IrqR8sbjU6qcBAu6_jm9QPB6sbvQqilnLLKuM_VFnq_4Cjy8nDpDDyTRlbrtVNBSjXSa9uM_nsJVlVxuEEHDtYaUv-8Cqbqt4odKnckMGsJcQvP9BhcKprJ7B9B9USvJc3J7F9D9yyVZRXBgpzHzVATm00)
<details>
<summary>접기/펼치기</summary>

```plantuml
@startuml
participant Server
participant Client1
participant Client2
participant Client3
participant Client4

Client1 -> Server: Login message (TCP)
Client2 -> Server: Login message (TCP)
Client3 -> Server: Login message (TCP)
Client4 -> Server: Login message (TCP)

note over Server, Client1
Waiting for all conference call client connection
end note

Client1 -> Server: Conference call info request
Server -> Client1: Client2, Client3, Client4 IP and Port for Video,Audio(TCP)
Client2 -> Server: Conference call info request
Server -> Client2: Client1, Client3, Client4 IP and Port for Video,Audio(TCP)
Client3 -> Server: Conference call info request
Server -> Client3: Client1, Client2, Client4 IP and Port for Video,Audio(TCP)
Client4 -> Server: Conference call info request
Server -> Client4: Client1, Client2, Client3 IP and Port for Video,Audio(TCP)

note over Server, Client1
Some delay and Consider Client1 as Host
end note

Client1 -> Server: Conference call start request
alt All clients have information
Server -> Client1: Start conference call response(TCP)
Server -> Client2: Start conference call response(TCP)
Server -> Client3: Start conference call response(TCP)
Server -> Client4: Start conference call response(TCP)
else
Server -> Client1: Not start conference call response(TCP)
Server -> Client2: Not start conference call response(TCP)
Server -> Client3: Not start conference call response(TCP)
Server -> Client4: Not start conference call response(TCP)
end

alt Start conference call response recieved
Client1->Client2: Connect for Video(TCP)
Client1->Client2: Video(TCP)/Audio(UDP)
Client2->Client1: Video(TCP)/Audio(UDP)

Client1->Client3: Connect for Video(TCP)
Client1->Client3: Video(TCP)/Audio(UDP)
Client3->Client1: Video(TCP)/Audio(UDP)

Client1->Client4: Connect for Video(TCP)
Client1->Client4: Video(TCP)/Audio(UDP)
Client4->Client1: Video(TCP)/Audio(UDP)

Client2->Client3: Connect for Video(TCP)
Client2->Client3: Video(TCP)/Audio(UDP)
Client3->Client2: Video(TCP)/Audio(UDP)

Client2->Client4: Connect for Video(TCP)
Client2->Client4: Video(TCP)/Audio(UDP)
Client4->Client2: Video(TCP)/Audio(UDP)

Client3->Client4: Connect for Video(TCP)
Client3->Client4: Video(TCP)/Audio(UDP)
Client4->Client3: Video(TCP)/Audio(UDP)
end
@enduml
```
</details>


## Login sequence
- Action item : Need to define message structure

![Login](https://www.plantuml.com/plantuml/svg/VOzH2i8m38RVSueUG2-m1na8Wg0W3dmlNJO2NJhRTE3jBIn89s9V_fBytv-aJMAZvCd3N9GSpPR573qXowRKOLmm0d0GDA5yrRJJJcCkOIGsTtncJ09WdT1Y1TK7gvZzuJTWhfYI7R42TUGgDVZ0ICDB-JCF8KvMA71XlMYvoywLH33bVH9qbsRhAIkaEN12G9zGUoTBFaVyowkduha7wF7xWfMg-LiCsyaLfIPeIrgU_1i0)
<details>
<summary>접기/펼치기</summary>

```plantuml
@startuml
participant Client
participant Server

note over Client, Server: Login Request

activate Client
Client -> Server: Login Request Message

activate Server
Server -> Server: Verify Login Information

alt Login Success
    Server -> Client: Login Success Response
else Login Failure
    Server -> Client: Login Failure Response
end

deactivate Server
Client -> Client: Process Response

deactivate Client
@enduml
```
</details>
