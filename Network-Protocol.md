## Conference call data flow
### Server - Client
- Login from client to server (3-way handshaking omitted) 
- Share conference call information from server to each client
  * each client IP
  * client port (video)
  * client port (audio)

### Client - Client
- Start connection directly between client through UDP? or same as Demo program
[![](https://mermaid.ink/img/pako:eNqlVE1r3DAQ_SuDTltwU1v2brM6BELSQyCUQNoUii-KNXZFbWkryyHpsv-9sx_2ekk2sRsdhDzz3hu98aAly6xCJliNfxo0GV5qWThZpQZoLaTzOtMLaTzcontA9zx-UWo0PjqW4McS8bFEQgmHmQdX3E_4dBpAu33YUnYVP56dbe8k4NoW2kCFdS0LhMm3i5sDKB8OjYdDk7egW_BX6xEsoaAF_5Daa1NAbh1k1uTo1o2HTJYl1J76gaoly9Ifh8BubXXpNrvGCIoY1XoPWmftIYErk9u-nxdE-IFI9H8i8csifJRI8oZIfCCyl9n3vWV2zs5zT2GaMf2ACjTRXSW9tgbkvW02HTc0gOsA9CX3g9dJ3WmFdlP703mjtJ18v-x72c9f928GMaJ-Dwcx4nfUSAYyktE1-Dt8jO_ueB989K3G13jdOY12amhjAauQxlAreoyX61zK_C-sMGWCjkq63ylLzYpwsvH29slkTHjXYMCahZK-fbiZyGVZd9EvSnvruiA9sz-trfrfTCzZIxNxdBLSSubzkH-O55yfBuyJiSicnYR8NpvO4igKOQ9PVwH7u5GIVv8AYCfstA?type=png)](https://mermaid.live/edit#pako:eNqlVE1r3DAQ_SuDTltwU1v2brM6BELSQyCUQNoUii-KNXZFbWkryyHpsv-9sx_2ekk2sRsdhDzz3hu98aAly6xCJliNfxo0GV5qWThZpQZoLaTzOtMLaTzcontA9zx-UWo0PjqW4McS8bFEQgmHmQdX3E_4dBpAu33YUnYVP56dbe8k4NoW2kCFdS0LhMm3i5sDKB8OjYdDk7egW_BX6xEsoaAF_5Daa1NAbh1k1uTo1o2HTJYl1J76gaoly9Ifh8BubXXpNrvGCIoY1XoPWmftIYErk9u-nxdE-IFI9H8i8csifJRI8oZIfCCyl9n3vWV2zs5zT2GaMf2ACjTRXSW9tgbkvW02HTc0gOsA9CX3g9dJ3WmFdlP703mjtJ18v-x72c9f928GMaJ-Dwcx4nfUSAYyktE1-Dt8jO_ueB989K3G13jdOY12amhjAauQxlAreoyX61zK_C-sMGWCjkq63ylLzYpwsvH29slkTHjXYMCahZK-fbiZyGVZd9EvSnvruiA9sz-trfrfTCzZIxNxdBLSSubzkH-O55yfBuyJiSicnYR8NpvO4igKOQ9PVwH7u5GIVv8AYCfstA)
<details>
<summary>접기/펼치기</summary>

```
sequenceDiagram
    participant Server
    participant Client1
    participant Client2
    participant Client3
    participant Client4
 rect rgb(255, 255, 255)
    Client1->>Server: Login message (TCP)
    Client2->>Server: Login message (TCP)
    Client3->>Server: Login message (TCP)
    Client4->>Server: Login message (TCP)

    Note over Server: Waiting for conference call started

    alt conference call started
        Server->>Client1: Send Client2, Client3, Client4 Info (TCP)
        Server->>Client2: Send Client1, Client3, Client4 Info (TCP)
        Server->>Client3: Send Client1, Client2, Client4 Info (TCP)
        Server->>Client4: Send Client1, Client2, Client3 Info (TCP)

        Note over Client1,Client2: After recived information about connection  

        Client1->>Client2: Video(TCP)/Audio(UDP)
        Client2->>Client1: Video(TCP)/Audio(UDP)
        Client1->>Client3: Video(TCP)/Audio(UDP)
        Client3->>Client1: Video(TCP)/Audio(UDP)
        Client1->>Client4: Video(TCP)/Audio(UDP)
        Client4->>Client1: Video(TCP)/Audio(UDP)
        Client2->>Client3: Video(TCP)/Audio(UDP)
        Client3->>Client2: Video(TCP)/Audio(UDP)
        Client2->>Client4: Video(TCP)/Audio(UDP)
        Client4->>Client2: Video(TCP)/Audio(UDP)
        Client3->>Client4: Video(TCP)/Audio(UDP)
        Client4->>Client3: Video(TCP)/Audio(UDP)
    end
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
