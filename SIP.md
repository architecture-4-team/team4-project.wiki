# Registration 
Here is a simplified diagram showing the flow of SIP messages between the User Agent (UA) and the Server, excluding the authentication part:
아래는 사용자 에이전트와 서버 간의 SIP 메시지 흐름을 보여주는 간소화된 다이어그램입니다. 인증 부분을 제외하고 사용자 에이전트가 서버에 등록하는 과정을 설명합니다.

```plantuml
@startuml
actor User
participant UserAgent as UA
participant Server

User -> UA: REGISTER
UA -> Server: REGISTER Request
Server --> UA: 200 OK

@enduml
```

In the above diagram, it illustrates the process where the user registers with the server through the User Agent. The user sends a REGISTER message to request registration, and the User Agent forwards it to the server. The server processes the registration and responds with a 200 OK message.

This diagram demonstrates the basic exchange of SIP messages between the User Agent and the Server, without including the authentication process.

위 다이어그램에서는 사용자가 사용자 에이전트를 통해 서버에 등록하는 과정을 보여줍니다. 사용자는 REGISTER 메시지를 보내어 등록을 요청하고, 사용자 에이전트는 이를 서버에 전달합니다. 서버는 성공적으로 등록을 처리한 후 200 OK 응답을 보냅니다.

이 다이어그램은 사용자 에이전트와 서버 간의 기본적인 SIP 메시지 교환을 보여주고 있습니다. 인증 과정은 제외되었으므로, 서버로부터 인증이 필요한 응답이 오는 경우나 사용자 에이전트가 인증 정보를 보내는 부분은 포함되지 않습니다.

# Call Flow 
## INVITE 
```plantuml
@startuml
participant CallerUA as CU
participant CalleeUA as CA

CU -> CA: Invite Request
CA --> CU: 100 Trying
CA --> CU: 180 Ringing
CA --> CU: 200 OK
CallerUA --> CalleeUA: ACK
@enduml
```

CallerUA initiates the call by sending an Invite message, and CalleeUA responds with a 100 Trying message along with a 180 Ringing message. This informs CallerUA about the call progress and indicates the ringing state.

CallerUA가 Invite 메시지를 전송하여 통화를 시작하고, CalleeUA는 100 Trying과 함께 180 Ringing 메시지를 전송합니다. 이를 통해 CallerUA는 통화 연결 상태를 나타내는 180 Ringing 메시지를 수신하게 됩니다. 

## BYE
```plantuml
@startuml

participant CallerUA as "CallerUA"
participant CalleeUA as "CalleeUA"

CallerUA -> CalleeUA: Invite
CalleeUA --> CallerUA: 100 Trying
CalleeUA --> CallerUA: 180 Ringing
CalleeUA --> CallerUA: 200 OK
CallerUA --> CalleeUA: ACK

... Call in progress ...

CallerUA -> CalleeUA: BYE
CalleeUA --> CallerUA: 200 OK

@enduml
```

This diagram illustrates the addition of the BYE message, which is sent by the CallerUA to initiate the call termination. The CalleeUA responds with a 200 OK message to confirm the termination.

이 다이어그램은 CallerUA가 통화 종료를 시작하기 위해 보내는 BYE 메시지가 추가되는 과정을 보여줍니다. CalleeUA는 종료 확인을 위해 200 OK 메시지로 응답합니다.

## CANCEL
```plantuml
@startuml

participant CallerUA as "CallerUA"
participant CalleeUA as "CalleeUA"

CallerUA -> CalleeUA: Invite
CalleeUA --> CallerUA: 100 Trying
CalleeUA --> CallerUA: 180 Ringing
CalleeUA --> CallerUA: 200 OK
CallerUA --> CalleeUA: ACK

... Call in progress ...

CallerUA -> CalleeUA: CANCEL
CalleeUA --> CallerUA: 200 OK to CANCEL

@enduml

```

This diagram includes the SIP CANCEL message. The CallerUA sends the CANCEL message to cancel the call, and the CalleeUA responds with a 200 OK message to acknowledge the cancellation request.

이 다이어그램은 SIP CANCEL 메시지를 포함하고 있습니다. CallerUA는 CANCEL 메시지를 전송하여 통화를 취소하고, CalleeUA는 200 OK 메시지로 CANCEL 요청을 수락합니다.