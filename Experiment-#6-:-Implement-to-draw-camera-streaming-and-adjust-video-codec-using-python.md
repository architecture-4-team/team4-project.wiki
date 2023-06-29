# Experiment 6: Implement to draw camera streaming and adjust video codec using python
 

## Results and recommendations 
Possible ( using opencv-python ) 

## Objective 
Check the feasibility of implementing the user application and server application in python rather than the unfamiliar C++ language. 

## Status
Concluded

## Expected outcomes
executable prototype 
```python
import sys
import cv2
import ctypes
from PyQt5.QtCore import Qt, QTimer
from PyQt5.QtGui import QImage, QPixmap
from PyQt5.QtWidgets import QApplication, QLabel, QWidget, QVBoxLayout


class VideoPlayer(QWidget):
    def __init__(self):
        super().__init__()

        # self.openh264 = ctypes.CDLL("openh264-2.3.1-win64.dll")

        self.video_label = QLabel(self)
        layout = QVBoxLayout()
        layout.addWidget(self.video_label)
        self.setLayout(layout)

        # 카메라 열기
        self.video_capture = cv2.VideoCapture(0)

        # 코덱 설정
        # self.fourcc = cv2.VideoWriter_fourcc(*'avc1')   # H.264
        # self.out = cv2.VideoWriter('output.mp4', self.fourcc, 30.0, (320, 240))
        # self.fourcc = cv2.VideoWriter_fourcc(*'HEVC')
        # self.out = cv2.VideoWriter('output.mp4', self.fourcc, 30.0, (640, 480))
        self.fourcc = cv2.VideoWriter_fourcc(*'MJPG')
        self.out = cv2.VideoWriter('output.avi', self.fourcc, 30.0, (320, 240))

        self.timer = QTimer()
        self.timer.timeout.connect(self.update_frame)
        self.timer.start(30)

    def update_frame(self):
        ret, frame = self.video_capture.read()
        if ret:
            # H.264 코덱을 사용하여 프레임을 인코딩
            self.out.write(frame)

            # OpenCV에서 읽은 이미지를 Qt 이미지로 변환
            img = QImage(frame, frame.shape[1], frame.shape[0], QImage.Format_RGB888).rgbSwapped()

            # Qt 이미지를 QPixmap으로 변환하여 QLabel에 표시
            pixmap = QPixmap.fromImage(img)
            self.video_label.setPixmap(pixmap)

            # rgb_image = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
            # h, w, ch = rgb_image.shape
            # bytes_per_line = ch * w
            # q_image = QImage(rgb_image.data, w, h, bytes_per_line, QImage.Format_RGB888)
            # pixmap = QPixmap.fromImage(q_image)
            # self.video_label.setPixmap(pixmap.scaled(self.video_label.size(), Qt.KeepAspectRatio, Qt.SmoothTransformation))

    def closeEvent(self, event):
        self.video_capture.release()
        self.out.release()
        self.timer.stop()
        super().closeEvent(event)


if __name__ == '__main__':
    app = QApplication(sys.argv)
    player = VideoPlayer()
    player.show()
    sys.exit(app.exec_())
```


## Resources required
 - Windows 11
 - python 3.10 

## Experiment description
 - chatgpt 

## Duration
 - 0.5 day 

## Links and references
N/A