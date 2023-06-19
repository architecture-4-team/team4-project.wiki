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

---
## Camera/Display 

_**Camera.cpp**_

OpenCamera(void) : openCV VideoCapture() API로 webcam을 연결할 수 있도록 class 초기화

CloseCamera(void) : camera class의 release

GetCameraFrame(std::vector &sendbuff) : 일정 주기(videoClient/videoServer의 thread 동작주기)로 동작하여 open된 cv class에 data를 저장함. OpenCV의 rotate 함수로 180도 회전, imencode 함수로 still image codec으로 encoding 수행하여 frame matrix 구조체에 data 저장함

해당 imencode의 argument를 변경하여 codec을 변경할 수 있음. (ex. jpg, webp, tiff, png 등) 단, parameter에 codec별 설정의 변경이 필요함. 주요 factor로 quality를 정할 수 있음.

_**VideoClient.cpp**_

DWORD WINAPI ThreadVideoClient(LPVOID ivalue) : socket 연결을 통하여 전송 받은 buffer data를 확인하여(review 필요함) OPENCV의 imdecode function으로 decoding 처리함. 처리된 data는 CV matrix인 &ImageIn에 저장됨. 이후 displayImage function으로 propagated 되어, SetupBitMapInfo으로 압축 header 정보가 획득되며, 이후 StretchDIBits API를 이용하여 화면에 출력됨.

_**VideoServer.cpp**_

videoClient.cpp와 동일 구조로 영상 처리 수행됨