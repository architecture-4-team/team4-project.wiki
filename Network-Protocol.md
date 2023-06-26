## Conference call data flow
### Server - Client
- Login from client to server (3-way handshaking omitted) 
- Share conference call information from server to each client
  * each client IP
  * client port (video)
  * client port (audio)

### Client - Client
- Start connection directly between client through UDP? or same as Demo program
[![](https://mermaid.ink/img/pako:eNqlVE1PwzAM_SuRTyAVaNMyWA5ICDggIYTEl4R6CY07ItpkpOnEmPbfCdvadWJjLfMpfX5-znOtTCDRAoFBgR8lqgQvJR8YnseKuBhyY2Uih1xZco9mhOY3fpFJVDbYlKCbEuGmRBSreWqhfHB2Nu_NyI0eSEVyLAo-QLL3cHG336TS9tSwPTXaRp2Tb7VFoh2LVORnLq1UA5JqQxKtUjQ_AyYJzzJSWOcbRVXMM7uZQhYx13W3WQyGOUSJyrtXOasOEblWqW76WSNCV0SC_4mE60VoJ5Foi0i4IrKUWc69qqydnafWwQYTOUJBpCs3ObdSK8JfdTmbuMJkBpCm5HLxaqknKVDPeh-dl0LqvcfLppfl_tX_plVF0Jxhq4pwhx5Ry4qocw-6g4_u0-3ug3a-Vfcefzt3qx0r8CBHt4NSuBd38pOIwb5hjjEwdxTcvMcQq6nj8dLq-7FKgFlTogflUHBbvc7AUp4VNXolpNWmBt1b-qJ13vwGNoFPYGFw6LuI-n2fnoR9Sk89GAML_N6hT3u9414YBD6l_unUg6-ZRDD9Bmtm5Zc?type=png)](https://mermaid.live/edit#pako:eNqlVE1PwzAM_SuRTyAVaNMyWA5ICDggIYTEl4R6CY07ItpkpOnEmPbfCdvadWJjLfMpfX5-znOtTCDRAoFBgR8lqgQvJR8YnseKuBhyY2Uih1xZco9mhOY3fpFJVDbYlKCbEuGmRBSreWqhfHB2Nu_NyI0eSEVyLAo-QLL3cHG336TS9tSwPTXaRp2Tb7VFoh2LVORnLq1UA5JqQxKtUjQ_AyYJzzJSWOcbRVXMM7uZQhYx13W3WQyGOUSJyrtXOasOEblWqW76WSNCV0SC_4mE60VoJ5Foi0i4IrKUWc69qqydnafWwQYTOUJBpCs3ObdSK8JfdTmbuMJkBpCm5HLxaqknKVDPeh-dl0LqvcfLppfl_tX_plVF0Jxhq4pwhx5Ry4qocw-6g4_u0-3ug3a-Vfcefzt3qx0r8CBHt4NSuBd38pOIwb5hjjEwdxTcvMcQq6nj8dLq-7FKgFlTogflUHBbvc7AUp4VNXolpNWmBt1b-qJ13vwGNoFPYGFw6LuI-n2fnoR9Sk89GAML_N6hT3u9414YBD6l_unUg6-ZRDD9Bmtm5Zc)
<details>
<summary>접기/펼치기</summary>

```
sequenceDiagram
    participant Server
    participant Client1
    participant Client2
    participant Client3
    participant Client4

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
