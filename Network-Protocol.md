## Conference call data flow
### Server - Client
- Login from client to server (3-way handshaking omitted) 
- Share conference call information from server to each client
  * each client IP
  * client port (video)
  * client port (audio)

### Client - Client
- Start connection directly between client through UDP? or same as Demo program
![](https://www.plantuml.com/plantuml/svg/hP8zQyCm48Pt_OeRMqWebZHb22dfKkXWw4TdOLsCG9Q2BFVtLxLzBIN-K6aMsvmUFxfxkKCRLOXTOzavlKrbpif5UCRmWU5NwMWDkbXCrFX4JKpK96EZ1BRxyOeTFFdQE6YmRLMDSFDoB6z7ZETX8W-JQnXpFYBuT4xZloiJZQlXv0DKtfqmeAiGAcKjzB6XPkWqVFt8b8spqE1B3L2AEufkGtdHXuJ74bIIbZx4_kOtez5lxZjjVD_eXOsJhRY6JLpO-3ziSjucrcsqBzizJTepm-dT0Bu-_2mCSSKoz-qJovpugqykSpBJntFxoyyblxyCdyZrhSw1JhD3UdID_GG0)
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

note over Server
Waiting for conference call started
end note
alt conference call started
Server -> Client1: Client2, Client3, Client4 IP and Port for Video,Audio(TCP)
Server -> Client2: Client1, Client3, Client4 IP and Port for Video,Audio(TCP)
Server -> Client3: Client1, Client2, Client4 IP and Port for Video,Audio(TCP)
Server -> Client4: Client1, Client2, Client3 IP and Port for Video,Audio(TCP)

Client1->Client2: Video(TCP)/Audio(UDP)
Client2->Client1: Video(TCP)/Audio(UDP)
Client1->Client3: Video(TCP)/Audio(UDP)
Client3->Client1: Video(TCP)/Audio(UDP)
Client1->Client4: Video(TCP)/Audio(UDP)
Client4->Client1: Video(TCP)/Audio(UDP)
Client2->Client3: Video(TCP)/Audio(UDP)
Client3->Client2: Video(TCP)/Audio(UDP)
Client2->Client4: Video(TCP)/Audio(UDP)
Client4->Client2: Video(TCP)/Audio(UDP)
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
