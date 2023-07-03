## Jitter Buffer
```
Jitter관련 각종 설정 및 solution
This element reorders and removes duplicate RTP packets as they are received from a network source.
```

[Web Link](https://gstreamer.freedesktop.org/documentation/rtpmanager/rtpjitterbuffer.html?gi-language=c)

rtpjitterbuffer 요소에는 다양한 속성들이 있으며, RTP 스트림의 패킷 지연을 관리하고 제어하기 위해 사용됩니다. 주요한 몇 가지 속성들을 설명해드리겠습니다:

**latency **(정수 타입, 기본값: 200): Jitter buffer의 대기 시간을 나타냅니다. 이 속성은 지연을 허용하는 최대 시간을 밀리초 단위로 설정합니다. 지연 시간이 너무 낮으면 RTP 패킷이 지나치게 조기에 처리되어 버릴 수 있으며, 지연 시간이 너무 높으면 재생 지연이 발생할 수 있습니다. 적절한 값을 선택하여 네트워크 지연을 보상하는 데 사용합니다.

**do-lost **(부울 타입, 기본값: false): 이 속성을 true로 설정하면, Jitter buffer가 패킷 손실을 처리합니다. RTP 패킷이 손실되는 경우, Jitter buffer는 해당 패킷을 복원하기 위해 재생할 수 있는 이전의 패킷을 사용합니다. 이를 통해 패킷 손실로 인한 재생 문제를 완화할 수 있습니다.

**do-retransmission **(부울 타입, 기본값: false): 이 속성을 true로 설정하면, Jitter buffer는 재전송(retransmission)을 지원하는 RTP 페이로드에 대한 처리를 수행합니다. 재전송은 손실된 패킷을 재전송하여 패킷 손실을 보상하는 메커니즘입니다. Jitter buffer는 재전송된 패킷을 수신하고 적절한 순서로 재정렬하여 재생에 사용합니다.

**max-dropout** (정수 타입, 기본값: 0): 이 속성은 Jitter buffer가 패킷의 "dropout"을 얼마나 허용할지를 결정합니다. Dropout은 연속된 패킷이 일시적으로 누락되는 현상을 나타냅니다. max-dropout 값을 설정하여 연속된 패킷의 최대 허용 개수를 지정할 수 있습니다. 값이 0인 경우 dropout을 허용하지 않습니다.

**max-misorder** (정수 타입, 기본값: 0): 이 속성은 Jitter buffer가 패킷의 "misordering"을 얼마나 허용할지를 결정합니다. Misordering은 패킷의 도착 순서가 변경되는 현상을 나타냅니다. max-misorder 값을 설정하여 도착 순서가 변경된 패킷의 최대 허용 개수를 지정할 수 있습니다. 값이 0인 경우 misordering을 허용하지 않습니다.

**drop-on-latency** (부울 타입, 기본값: false): 이 속성을 true로 설정하면, Jitter buffer는 대기 시간(latency)을 초과하는 패킷을 버립니다. 대기 시간을 초과하는 패킷은 네트워크 지연이나 시스템 부하 등으로 인해 일시적으로 도착이 지연되어 재생에 사용하기에 적합하지 않은 패킷입니다. 이 속성을 사용하여 지연 시간 초과 패킷을 제거하여 재생 문제를 완화할 수 있습니다.
