## Conference call sequence
### Normal condition command flow
![img1](https://www.plantuml.com/plantuml/svg/fPR1Rjim38RlVWeUDw3544kd7eeMsM45XY50kkuiM4mcG9OoISxGjvzaMt6NAexaNbgRvizF97uHUR2E6TUriZhu_w8H1wOSRD4SqVmNMak1ogqIiJeH8uaOhQgn2DpUZuWx-AxtGa6Brh8zmgVdzURpc5RdfP6yD7ejhLBQ8MZ_VKoxEVNyYmadr1vssW2J4XgjTcXGDGXD_zxdXR32nWcjAbGSGhrao-ipkL0x3GR_T6XTDIJvz4Y_YsEEvo7nWSBJ1fWdRRHn_U5U14TzyzXneTEJBANNaRvQJYUBwUGTlIwcqyLqUfbEhjDdxBJLBG97oLv3ZN0ewzKcVWTcuPkshin4_Jq-zSAaWyUJCotyPaVikpKj2mPDsMmRAhppja5xqChYq5N27qjaP9cCvibGMWo3WrTqOSx25q6UQlc7JxBBsbug9SkbD5-AYbV115VcvHyQWKVaqM6tzzEz7xRPvEw-SY9n-lXbyF_FhzFcYNchItdd1KakcSoJIJ6PvfBfF9dcaklSdklIdkjSCiqYP_ISIoQvP596dfaDAZwtZPzsyH7-CkN0QN1eMg6O6svBsHwUj74NIwqFy3o6XLPWkwP1QtUTX4uv8M7w3P5QKb6ARrbhh_7lRSiKZsCxFzkCyeL9mI_ija9Y_M4YUQCxMrL98lamaHOIQJ4ncEx1_-bQ-Gy0)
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
else not yet delivered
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

note over Server, Client1
If Client1 want to terminate call
end note

Client1 -> Server: Conference call terminate request
loop Termination successful until all client
Server -> Client1: Terminate Conference Call Command(TCP)
Client1 -> Server: Terminate Conference Call Valid(TCP)
Server -> Client2: Terminate Conference Call Command(TCP)
Client2 -> Server: Terminate Conference Call Valid(TCP)
Server -> Client3: Terminate conference call Command(TCP)
Client3 -> Server: Terminate Conference Call Valid(TCP)
Server -> Client4: Terminate conference call Command(TCP)
Client4 -> Server: Terminate Conference Call Valid(TCP)
end
@enduml
```
</details>

### Server - Client
- Login from client to server (TCP 3-way handshaking omitted) [Login request](#Login-request)
- Share conference call information from server to each client [Conference call information request](#Conference-call-information-request)
- Start conference call command [Conference call start request](#Conference-call-start-request)
- Terminate conference call command [Conference call terminate request](#Conference-call-terminate-request)
```diff
possible command
! Start
! Do not Start(?)
! Terminate conference call
```

### Client - Client
```diff
Action item
- Decide TCP/UDP
```

## Login request
```diff
Action item
- Need to define message structure
- What to be an ID
```
Client -> Server (Login request message)
```diff
Data
+ message type (Login request)
+ ID (email address, name, ...)
+ password
+ IP address
```
Server -> Client (Login response message)
```diff
Data
+ message type (Login response)
+ message status (Login status : Valid/Invalid)
```
![img2](https://www.plantuml.com/plantuml/svg/VOzH2i8m38RVSueUG2-m1na8Wg0W3dmlNJO2NJhRTE3jBIn89s9V_fBytv-aJMAZvCd3N9GSpPR573qXowRKOLmm0d0GDA5yrRJJJcCkOIGsTtncJ09WdT1Y1TK7gvZzuJTWhfYI7R42TUGgDVZ0ICDB-JCF8KvMA71XlMYvoywLH33bVH9qbsRhAIkaEN12G9zGUoTBFaVyowkduha7wF7xWfMg-LiCsyaLfIPeIrgU_1i0)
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

## Conference call information request
```diff
Action item
- Need to define message structure
```
Client -> Server (Conference call information request message)
```diff
Data
+ message type (conference call information request)
+ ID
```
Server -> Client (Conference call information response message)
```diff
Data
+ Message type (Conference call information response)
+ Message status (Conference call information response status : Valid/Invalid)
+ if status is valid, then Structure of below information included (i.e. for C1, all others(C2,C3,C4) needed) [1...many]
++ the destination client IP
++ the destination client port (video)
++ the destination client port (audio)
```
![img3](https://www.plantuml.com/plantuml/svg/bP11QiGm34NtEeKEq5wWYpAGrImAPGhTc-Id61GvjHIVlm6Rr4sXPR9HiFGUNxgOX-pR8hJkDOvn3UeyI8JwZwStv89CfCd1QVzjGm-jyyH3qXaPEeA78C9NdLDUWiUaVCFd1dEYC7eimT5egeKVd-_Hy0lCmWSwNOjNIwzxpMc4MPT0_F2y1uaJyVxz1c_m757mLw0JMfVvRmLRane8OZY2NBNqKKw-rZsclnqw4KquNw5odQ6xGYDxgWxH1JfjYtm1)
<details>
<summary>접기/펼치기</summary>

```plantuml
@startuml
participant Client
participant Server

note over Client, Server: Conference Call Information Request

activate Client
Client -> Server: Conference Call Information Request Message

activate Server
Server -> Server: Process Request

alt Request Valid
    Server -> Server: Retrieve Conference Call Information
    Server -> Client: Conference Call Information Response
else Request Invalid
    Server -> Client: Invalid Request Response
end

deactivate Server
Client -> Client: Process Response

deactivate Client
@enduml
```
</details>

## Conference call start request
```diff
Action item
- Need to define message structure
```
Client -> Server (Conference call start request message)
```diff
Data
+ message type (conference call start request)
+ ID
```
Server -> Client (Conference call start response message)
```diff
Data
+ Message type (conference call start response)
+ Message status (conference call start response status : Valid/Invalid)
```
![img4](https://www.plantuml.com/plantuml/svg/ZP71IiOm48Jl-nJx0Fe27gJGamT1B7WFwIY1kAd9jizlQc8JAuM_botTcMycpP3KH5q_FIrvEkiM8ygZTn3zysb2t12992WuvDSgkgkR1nw3l2D2B7WqtlEqa_aLNokI4XchRZEANtWPVFzu6u2VaPBvG0UgbSheGIynsApkidtZl1dlPkBy_3FMn5EFaxRqlcgxxVISbPOW2GIVS2G_oS_sWbUtXxenP2QQSJvsyJL2T-pgRAxsruTCss_x6m00)
<details>
<summary>접기/펼치기</summary>

```plantuml
@startuml
participant Client
participant Server

note over Client, Server: Conference Call Start Request

activate Client
Client -> Server: Conference Call Start Request Message

activate Server
Server -> Server: Process Request

alt Request Valid
    Server -> Server: Start Conference Call
    Server -> Client: Conference Call Start valid Response
else Request Invalid
    Server -> Client: Invalid Request Response
end

deactivate Server
Client -> Client: Process Response

deactivate Client
@enduml
```
</details>

## Conference call terminate request
```diff
Action item
- Need to define message structure
```
Client -> Server (Conference call terminate request message)
```diff
Data
+ message type (conference call terminate request)
+ ID
```
Server -> Client (Conference call terminate response message)
```diff
Data
+ Message type (conference call terminate response)
```
Client -> Server (Conference call terminate status message)
```diff
Data
+ message type (conference call terminate status request)
+ message type (conference call terminate status : Valid/Invalid)
+ ID
```
![img5](https://www.plantuml.com/plantuml/svg/bLB1JiCm3BtdAtm42Nw00veqYHiIslW1ath8akkKnAd4t-FGGjV32il5ZltytekLNJ7CLdi9WqUEFA0Qx8L9RLKwKXufXw3929AdC-XkxZp0A-MU5RszJtgYJ1ezHH4uq4UbOY5WD1uROXQO0jm__fy4dgaKVASpijdQ5Cx9NdAAZbxq9QNXLuAJGgcn8KvLeAgnG5EAaxc5RxAvOSxlVO_QRRpmRvA0OYjpnyNSsoVWZo_mStbnRV10fJhNpOZ2tUttmDPo6ZYG55gHF24BTLUeiLwbfrteQBskIzMTbziN_G80)
<details>
<summary>접기/펼치기</summary>

```plantuml
@startuml
participant Client
participant Server

note over Client, Server: Terminate Conference Call Request

activate Client
Client -> Server: Terminate Conference Call Request Message

activate Server
Server -> Server: Process Request

loop Termination successful until all client
Server -> Client: Terminate Conference Call Command

activate Client
Client -> Client: Terminate Conference Call
alt Termination Successful by a client
    Client -> Server: Termination Result (valid)
    Server -> Server: Process Result
else Termination Failed
    Client -> Server: Termination Result (invalid)
    Server -> Server: Process Result
end
deactivate Client
end
deactivate Client
@enduml
```
</details>