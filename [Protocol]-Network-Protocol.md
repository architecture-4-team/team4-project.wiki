## 1:1 call
| State machine  | Sequence diagram |
| ------------- | ------------- |
| <img src="http://www.plantuml.com/plantuml/svg/VO_FIiH03CRlUOev2_i2FSYgArWGXVKe7ieab4AQaJOZYFZkPhBKZgLucKdo-xxyESxQJPf7XjUhjt0uN8Udf8-fxmbRWIfsLf91UikQGA8qXJWHMZHqFCDA5osXIpyw7l0VQJsc2OFiwxTRF6SrDQS-POMgjZt2BbHQr_dwlRH59YYFPoSRP1r2un4iQK5d2oxehcCEBoHQSs_aK28nB6edKXp6RcAaTtMsSPqeMYE2YzJ9Gs8qKhwbN1dk1NqFAFplb3FDUIG7UuxrsDiyVnfe9QQnxEFKYtksRpYIO1xv1m00" width="450" alt="StateMachine"> | <img src="https://www.plantuml.com/plantuml/svg/hLBBQiCm4BphAuRSUuXBBu6KfCQ7G0c5feKUDywcKP4beKUWVr_PWhgnSH_Gas1sTdPsLYiVo8NOA24e1gDZisSdRC9aBItfWDcJPuUrjPZFG1wHvfVrHtRdp52ofY2DxdYU9cIAB4E544aBLxU9YWKss-VDhXAa0c9BfPOAwM6EHoKrGm1egQcXxLkWN6_BwZxZsWI6QNtaMarAWVL1iF8y4Dn7_zurzHkZ-3Trepktf0-WCqb5UyNVJolwxPCcH9S1rJNRzEHP7JynFzDQbsNri1kPpd2svVYDwrvXOE5w99aNdihXXo2oyUKI17iocdD5QbXdNXrxZrGJbzUTWqBWnWQFOD0gX9FqkJEF-_e_xbwgWRSnLcJiRpURD36Cx6OKsNZ-fCzVvRTAJspK1m00" alt="Sequence diagram"> |

<details>
<summary>State Diagram 접기/펼치기</summary>

```plantuml
@startuml
[*] --> NotLoggedIn
NotLoggedIn --> LoggingIn : enter credentials
LoggingIn --> LoggedIn : valid credentials
LoggingIn --> NotLoggedIn : invalid credentials
LoggedIn --> LoggingOut : logout
LoggingOut --> NotLoggedIn
state LoggedIn {
[*] --> Idle
Idle --> Dialing : Dial
Dialing --> Ringing : Call Sent
Dialing --> Idle : Cancel
Ringing --> InCall : Accept
Ringing --> Idle : Decline
InCall --> Hold : Hold
InCall --> Idle : End Call
Hold --> InCall : Resume
Hold --> Idle : End Call
Idle --> Busy : Incoming Call
Busy --> Idle : End Call
}
@enduml
```
</details>

<details>
<summary>Sequence Diagram 접기/펼치기</summary>

```plantuml
@startuml

autonumber
participant "User App 1" as ua1
participant "Server Application" as sa
participant "User App 2" as ua2

ua1 -> sa : INVITE
alt user app 2 is offline 
    sa -> ua1 : CANCEL 
    note over ua1 : call end
else user app 2 is busy
    autonumber 2
    sa -> ua1 : CANCEL 
    note over ua1 : call end
else user app 2 is online and available
    autonumber 2
    sa -> ua2 : INVITE
end 

alt accept a call 
    ua2 -> sa : ACCEPT
    sa -> ua1 : ACCEPT
else reject a call 
    autonumber 3
    ua2 -> sa : CANCEL
    sa -> ua1 : CANCEL  
    note over ua1 : call end
end 

== a phone call in progress == 

alt user app 1 attempts to end this call  
    ua1 -> sa : BYE
    sa -> ua1 : BYE
    sa -> ua2 : BYE
    note over ua1 : call end
else user app 2 attempts to end this call
    autonumber 5
    ua2 -> sa : BYE
    sa -> ua2 : BYE
    sa -> ua1 : BYE 
    note over ua1 : call end
end 

@enduml
```
</details>

## Conference call sequence
### Updated ( 2023-07-13 <- 2023-07-12 <- 2023-07-11 )
![updated](https://www.plantuml.com/plantuml/svg/tLXHRzem47xthpZvXHUsAhQVKAcAA9EO4AtQhY-bganYDck9ZMA7JLhxt-UOegPcT22bALGy47pVNVY--xYSE3MMvxR8KeHuORKgigd8qG-P29XfRQVwDvexW8pbd2iB-4ha2v53RpvFPSojr0e3Ds3uIzWtimH1D56jA8fE-JJ-7EkivT45ZpR0YOCJGa8usG2d3auf3U5q0vmvE6CiX3E4kbrWK3YSWLH_bmgwNOG-dJXUq06f5lgd00wnLZEH2nKBY7cQ8gMj05tguN5zTmPNbhj3QU1uUZ8y6msEZwOdo8LNnNxbieohcSwyVA1dwvN1QaYuvLDk16hvx58qw9HLlvuFnsLLc2YOe1O0m9_AzSHYnotZAi4Tm2KOjyEmia9PWpj1eeiLXVHvfHOGjGpuWtO8oxNEFD1VmT8swx1A6ygxtU9ARpswHArUc5AwELZf6xvxhDpeyLaWqhH0f7Q1eYXwGu5eqmBHPWKAxBMxGAnfWTY-21JOAn3euU713ycIgvkDbSbNyAZz99md57C5HlnZMe9Ka0bL8EHILkDmNUoArXkbhaPpOUPQ6O5zBNpHkxmUzeSNlUi1zaLr3dXyVWsLG51XlLVRJSFjEhNKBnpXRqJvp7EkcLxeiDldsISoBbENi929q33NkMq3BnAvlBvhFvLvog0xPx3_PzpjtWru_S7TFnz_6LmEnlt1VRyt6htqgn4gWPlognpTQ1aB_vZsFmy78uTeQrA3hSd-sfhiQEleS6tj7RYLKUaX6fNMO5IwlqQbRsvKiYz6zHRSpgdi49tAQd0gsr-diZrqAjt6gRlFK_QwI_rEF1hqRWRbKXmkjZwmPVCyjkx5r0lYOM4RThRbwokJiT9z31UdS3tOMO-wDvfKy8MuhrEL5KFQB4FQF4FMB4FM6CDWRtz_bxxaHZwyFyb7zcSD38Dr_Rrx6FYJVkJkrS0mM67Vcs7GFLRhJX3-uMT0g4Ga29swzo9B_m80)

### Normal condition command flow
![img1](https://www.plantuml.com/plantuml/svg/hPP1Rren3CVlxrFus4gj9bvowg5gnGv3sW69hZj7YM6HyXoMv37rs-yH232MGbxQ4y7vsp_RSWnFFWWN-iuqw-5JIxqM5621ReFk7zFKQAGmoTZQZ8rbRBnfza7W_d6FU83lTgK9ElHUh11kNgRpsxsiBPEnCXc_9cl81WGxtEzbTuUQVmeTDArWQHq8Oq1QMg93aWWoVe-whPbG1csfGLAmZPSjUNhchcbfmU7l7dreTg91dkWFgSqf7vOE76Pp40DfRbs8oRrgXVRkkLVQPZfPGMyJVL9FPzLqzX-z7KtdrNJ-FfrTfryOfuNj41GQyHPZ34dvmTkbUn0UlbaVnWrHVCU7MeG9y7oOJ0-_n0PZjQuJSK0pOvQFA6tNRREyUHL6gzjON7PCwhtPXxpvA6yq7hTDXJSCeD3e8HQgYdRCQ5FGa5f_za5_Fj8VIJLnQ1OxrPclGx-sv74uI8qRL6aYxnzFwoMK9wyXHiu8ZvTVTk_bnzU3haswoNkwyu2ibCmkazbeCYybyyjaNafkIsjknzRSbf9vARcevW8oAoMpKlBLtY2fIzjxjan7-2CeGB0Gq7MQHDYzbd5x--YRThUnTWqlUxEs1BwN4hrVzWPw2jh0yJz7Rd4bLpndPJTY9iSB4T8YkF9pK9b4-vb9iDCGiZm9zfb9yCeaU7qIkm5-Gb9zP_u2)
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
Server -> Client1: Conference call start command (Valid)(TCP)
Server -> Client2: Conference call start command (Valid)(TCP)
Server -> Client3: Conference call start command (Valid)(TCP)
Server -> Client4: Conference call start command (Valid)(TCP)
else not yet delivered
Server -> Client1: Conference call start command (Invalid)(TCP)
Server -> Client2: Conference call start command (Invalid)(TCP)
Server -> Client3: Conference call start command (Invalid)(TCP)
Server -> Client4: Conference call start command (Invalid)(TCP)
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
Server -> Client1: Terminate Conference call command (Valid)(TCP)
Client1 -> Server: Terminate Conference call response (Valid)(TCP)
Server -> Client2: Terminate Conference call command (Valid)(TCP)
Client2 -> Server: Terminate Conference call response (Valid)(TCP)
Server -> Client3: Terminate conference call command (Valid)(TCP)
Client3 -> Server: Terminate Conference call response (Valid)(TCP)
Server -> Client4: Terminate conference call command (Valid)(TCP)
Client4 -> Server: Terminate Conference call response (Valid)(TCP)
end
@enduml
```
</details>

### Server - Client
- Login from client to server (TCP 3-way handshaking omitted) [Login request](#Login-request)
- Share conference call information from server to each client [Conference call information request](#Conference-call-information-request)
- Start conference call command [Conference call start request](#Conference-call-start-request)
- Terminate conference call command [Conference call terminate request](#Conference-call-terminate-request)

### Client - Client
- Similar with Demo
```diff
Action item
- Decide TCP/UDP for each video and audio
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
+ message status (Login response: Valid/Invalid)
```
![img2](https://www.plantuml.com/plantuml/svg/ZO_1IiH038RlUOeS5VG5FCY282meo2xiVMZ_NGBJJCra2hwz8yrY5G_syfSatvVChdeoRrEckQSCCYTrVie2zH-b8so14MbnSEc_CNGNdGT-AHTHFk2zeJfH6boMvBZArk3xnxy1VaMjwO8D62lNs88dc9m_Wj_hkTYKN8fsDdkKZsqOkf6uVz-6zOZhQaETYrRmpIbb6My9kI9wpqboC_oJt-iI1Xs9Hln-myfj3MzMlkxZGpYsL0pHhjlQb3y1)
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
    Server -> Client: Login response (Valid)
else Login Failure
    Server -> Client: Login response (Invalid)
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
+ Message status (Conference call information response : Valid/Invalid)
+ if status is valid, then Structure of below information included (i.e. for C1, all others(C2,C3,C4) needed) [1...many]
++ the destination client IP
++ the destination client port (video)
++ the destination client port (audio)
```
![img3](https://www.plantuml.com/plantuml/svg/dP11IyGm48Nlyolcw8B-0G-oqDCU15d1UsZVwa0wgPbf_Vi66qkge6Wk4v9vttipH_EGVHuZJQLABrDGvouAr7TFZyWBCf4c1wTohKtNzUUMkwGNP6WFxaACVD9BocDmISfdlCum9mgzon8SdnPhuPkxls3u7cRX6GsknbjBYtl8gOTPao3wndaAKGRYShuBp_0iMF1JeBsqplJR23ObDV3LX_c1tyHVM1ecec5BUDAbPlo_KMKS23eG3VYwj9NMShUbLKQhgarqBBHvZEy0)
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
    Server -> Client: Conference Call Information Response (Valid) with information
else Request Invalid
    Server -> Client: Conference Call Information Response (Invalid)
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
Server -> Client (Conference call start command message)
```diff
Data
+ Message type (conference call start command)
+ Message status (conference call start command status : Valid/Invalid)
```
![img4](https://www.plantuml.com/plantuml/svg/dP71IiOm48Jl-nHxLD0Ny225ddeGn8Bta8uIY9kQRFlyfgOnjIBy_BrisSn-C-nsIKtKvSFJdAkpRZQYt7i7qL-j4N5599AWu91_Tz7T_lB0VP0tH8W5zyPx7ZSol-1pGL8YOzMjHb7XfV3zusK0Va9AvXqDL2ELSWGzns2p-k3j6-VLU3SHv-_lO74yvJXfI-x_qwOvI0BVh9lFBS4d_7WFyjszaZX8PSf4DE6yYC9fnBQ8ocXJxGvTfkNxVm40)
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
    Server -> Client: Conference Call Start Response (valid)
else Request Invalid
    Server -> Client: Conference Call Start Response (Invalid)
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
Server -> Client (Conference call terminate command message)
```diff
Data
+ Message type (conference call terminate command)
```
Client -> Server (Conference call terminate response message)
```diff
Data
+ message type (conference call terminate response)
+ message type (conference call terminate response : Valid/Invalid)
+ ID
```
![img5](https://www.plantuml.com/plantuml/svg/bP31JiCm38RlUGeVGO8Nu80cLUA6X1WlO18FMNASaZYLU7ioib9wMDbwiUNQ___btnN3R3MA6rjbpoEgmI1CQglHdl94sJbDHf1QUrgwE_rvW3VAaHMDO4Xwe4pgMuiYy4gVbOevXzvuGgFPe1UuVxnS19wf5FoWHMn6w-Mls4jElcql_fBI-6l1IQ5KVzmuL86gnW979z_X5hsEkGKtf1XHmyOB_nTnABQ2sozmxr-0CnUqxrnm_J1J6PCMWfi9XSFjpybMFAMAEP92AvadPA5mbH_hLOuQNA1rPEUckpQkKRu1)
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
    Client -> Server: Termination response (valid)
    Server -> Server: Process Result
else Termination Failed
    Client -> Server: Termination response (invalid)
    Server -> Server: Process Result
end
deactivate Client
end
deactivate Client
@enduml
```
</details>