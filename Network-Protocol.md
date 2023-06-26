## Conference call data flow
### Server - Client
- Login from client to server (3-way handshaking omitted) 
- Share conference call information from server to each client
  * each client IP
  * client port (video)
  * client port (audio)

### Client - Client
- Start connection directly between client through UDP? or same as Demo program
![](https://mermaid.ink/svg/pako:eNqdVEFPwjAY_SvNd8Jk4tqVCT2QGPBg4oEE9WB2qVuZjazFrjMi4b9bhC1AhmPssHSv772-r9_yrSDWiQAGufgshIrFWPLU8CxSCC24sTKWC64smgrzJcwxOppLoSyuh0k9HNTDdAMbEVtk0rcO6fU8tH359GqztTvqejjcRmHoUadSoUzkOU8F6jyNJntEci4xOJdIm4nbbcfbhWUOUUmZyCtPLBcUPaiZPiknB3LcVh7Uy8mZctogD47kjnvYQZ-e7GBV34RM0ItMhL65KxLp3J7Hx02srrKBi_cLb-AGF_nSRi5t4UsuytvmztrkJS0ytPH9rzb3x4AHmTAZl4mbQKsNGIF9F5mIgLllws1HBJFaOx4vrJ4uVQzMmkJ4UCwSbstpBWzG53mF3ifSalOBbsq8ap3tfwNbwTewAHd999DBwCe3wYCQvgdLYNgPuz4Jw14YYOwT4vfXHvz8WeD1L5LJpFI)
<details>
<summary>접기/펼치기</summary>

```
sequenceDiagram
  participant Server
  participant Client1
  participant Client2
  participant Client3
  participant Client4
  rect rgb(255, 255, 204)
  Client1->>Server: Login message (TCP)
  Client2->>Server: Login message (TCP)
  Client3->>Server: Login message (TCP)
  Client4->>Server: Login message (TCP)
  Server->>Client1: Send Client2, Client3, Client4 Info (TCP)
  Server->>Client2: Send Client1, Client3, Client4 Info (TCP)
  Server->>Client3: Send Client1, Client2, Client4 Info (TCP)
  Server->>Client4: Send Client1, Client2, Client3 Info (TCP)
  end
  rect rgb(204, 255, 204)
  Client1->>Client2: P2P Video/Audio (UDP)
  Client2->>Client1: P2P Video/Audio (UDP)
  Client1->>Client3: P2P Video/Audio (UDP)
  Client3->>Client1: P2P Video/Audio (UDP)
  Client1->>Client4: P2P Video/Audio (UDP)
  Client4->>Client1: P2P Video/Audio (UDP)
  Client2->>Client3: P2P Video/Audio (UDP)
  Client3->>Client2: P2P Video/Audio (UDP)
  Client2->>Client4: P2P Video/Audio (UDP)
  Client4->>Client2: P2P Video/Audio (UDP)
  Client3->>Client4: P2P Video/Audio (UDP)
  Client4->>Client3: P2P Video/Audio (UDP)
  end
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
