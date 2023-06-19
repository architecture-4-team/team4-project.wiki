## Network

_**VideoClient.cpp**_ <br>
static SOCKET Client : Client에서 TCP연결을 위해 사용되는 Video data 전송용 소켓

_**VideoServer.cpp**_ <br>
static SOCKET Listen : 서버의 TCP 연결을 기다리는 동안 사용되는 소켓
static SOCKET Accept : Listen 소켓을 통해 연결 요청 수락시 생성되어 사용되는 서버의 Video data 전송용 TCP 소켓

_**VoipNetwork.cpp**_ <br>
static SOCKET VoipSocket : 서버에서 마이크로부터의 음성데이터를 UDP로 보내고 받기 위한 UDP 소켓

## VoIP
### Threads <br>
_**VoipNetwork.cpp**_ <br>
hThreadRecvUdp : 대기하면서 음성 UDP data가 recieving될때 동작하는 thread (VoipBufferQueue에 data저장) <br>
hThreadRenderToSpkr : VoipBufferQueue 에서 data를 읽어서 speaker로 보내주는 역할 <br>
hThreadCaptureMic : 마이크로 부터 신호를 읽어들이기를 기다리다, 음성 신호가 들어오면 Processing하여 UDP로 전송하는 역할 <br>

