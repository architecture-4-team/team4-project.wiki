## GUI 및 초기 동작 Sequence
https://docs.google.com/spreadsheets/d/1cVYLH8AiYvrLe4aaC8VKzdFJEp6ORUgnxUcWoWU5MDs/edit?usp=drive_link

## Network
Basic TCP socket programming flow <br>
![](https://t1.daumcdn.net/cfile/tistory/995C23465C7DD7E30B?original) <br>
Basic UDP socket programming flow <br>
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Ft1.daumcdn.net%2Fcfile%2Ftistory%2F2564D74C58D8F39828) <br>

_**VideoClient.cpp**_ <br>
static SOCKET Client : Client에서 TCP연결을 위해 사용되는 Video data 전송용 소켓

_**VideoServer.cpp**_ <br>
static SOCKET Listen : 서버의 TCP 연결을 기다리는 동안 사용되는 소켓 <br>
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

`TODO : OpenCV API로 Library interfacing 결정여부 / OpenCV 사용 시 codec 변경을 위한 interface, class구조 결정'

_**Camera.cpp**_

OpenCamera(void) : openCV VideoCapture() API로 webcam을 연결할 수 있도록 class 초기화

CloseCamera(void) : camera class의 release

GetCameraFrame(std::vector &sendbuff) 
: 일정 주기(videoClient/videoServer의 thread 동작주기)로 동작하여 open된 cv class에 data를 저장함. OpenCV의 rotate 함수로 180도 회전, imencode 함수로 still image codec으로 encoding 수행하여 frame matrix 구조체에 data 저장함.
해당 imencode의 argument를 변경하여 codec을 변경할 수 있음. (ex. jpg, webp, tiff, png 등) 단, parameter에 codec별 설정의 변경이 필요함. 주요 factor로 quality를 정할 수 있음.

`TODO: capture 주기 / processing time / buffer usage / encoding 결과물의 size 실측 및 buffer overflow 여부 / video codec 사용 가능성`

_**VideoClient.cpp**_

DWORD WINAPI ThreadVideoClient(LPVOID ivalue) 
: socket 연결을 통하여 전송 받은 buffer data를 확인하여(review 필요함) OPENCV의 imdecode function으로 decoding 처리함. 처리된 data는 CV matrix인 &ImageIn에 저장됨. 이후 displayImage function으로 propagated 되어, SetupBitMapInfo으로 압축 header 정보가 획득되며, 이후 StretchDIBits API를 이용하여 화면에 출력됨.

`TODO: 다중 Decoding 가능성 / Packet drop에 따른 video quality condition / video image copy/decoding latency`

_**VideoServer.cpp**_

videoClient.cpp와 동일 구조로 영상 처리 수행됨

---
## Audio 
OPUS codec : https://www.opus-codec.org/docs/html_api/index.html

`TODO: OPUS codec과 같은 구조의 다른 Audio Codec 확인 / Codec switching을 위한 interface, class 구조 결정`

>Sampling rates from 8 to 48 kHz
>Bit-rates from 6 kb/s 510 kb/s
>Support for both constant bit-rate (CBR) and variable bit-rate (VBR)
>Audio bandwidth from narrowband to full-band
>Support for speech and music
>Support for mono and stereo
>Frame sizes from 2.5 ms to 60 ms
>Good loss robustness and packet loss concealment (PLC)
>Floating point and fixed-point implementation


_**VoipVoice.cpp**_

>**func** : VoipVoiceStart (...): 
>
>>SetUpUdpVoipNetwork() : socket initiation, `TODO: detail`
>>
>>hEvent_MicThreadEnd : Mic thread 처리를 위한 event handler 
>>
>>hEvent_RenderThreadEnd : `TODO`
>>
>>encoder = _opus_encoder_create _: opus Audio encoder를 사용하기 위한 class struct 
>>
>>err = _opus_encoder_ctl _: opus Audio encoder의 bitrate(_**음질**_) 설정 
>>
>>decoder = _opus_decoder_create_ : opus Audio decoder를 사용하기 위한 class struct 
>>
>>hThreadRecvUdp : `TODO`
>>
>>hThreadRenderToSpkr : `TODO` Speaker Out/Decoding thread를 위한 class?
>>
>>hThreadCaptureMic : `TODO` Mic Recording/Encoding thread를 위한 class?
>>
>>voip 설정


