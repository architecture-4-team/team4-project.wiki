
Camera operation
---
**_Camera.cpp_**

OpenCamera(void) : openCV VideoCapture() API로 webcam을 연결할 수 있도록 class 초기화

CloseCamera(void) : camera class의 release 

GetCameraFrame(std::vector<uchar> &sendbuff) : 일정 주기(videoClient/videoServer의 thread 동작주기)로 동작하여 open된 cv class에 data를 저장함. 
OpenCV의 rotate 함수로 180도 회전,  imencode 함수로 still image codec으로 encoding 수행하여 frame matrix 구조체에 data 저장함 

해당 imencode의 argument를 변경하여 codec을 변경할 수 있음. (ex. jpg, webp, tiff, png 등) 
단, parameter에 codec별 설정의 변경이 필요함. 
주요 factor로 quality를 정할 수 있음. 


**_VideoClient.cpp_**

DWORD WINAPI ThreadVideoClient(LPVOID ivalue) : socket 연결을 통하여 전송 받은 buffer data를 확인하여(review 필요함) OPENCV의 imdecode function으로 decoding 처리함. 처리된 data는 CV matrix인 &ImageIn에 저장됨.
이후 displayImage function으로 propagated 되어, SetupBitMapInfo으로 압축 header 정보가 획득되며, 이후 StretchDIBits API를 이용하여 화면에 출력됨.

**_VideoServer.cpp_**

videoClient.cpp와 동일 구조로 영상 처리 수행됨

