# Hand Tracking

## Overview

2025년 11월에 진행한 개인 프로젝트로, MediaPipe를 이용해 웹캠 영상에서 손의 움직임을 추적하고 Unity 환경에 실시간으로 시각화한다.

## Implementation

- **Hand Recognition:** Python, OpenCV, MediaPipe를 이용해 한 손의 21개 랜드마크 좌표를 추출한다.
- **Data Transmission:** x, y 좌표를 보정한 뒤 63개의 좌표값을 UDP 통신으로 Unity에 전송한다.
- **Motion Tracking:** Unity C# 스크립트에서 수신한 좌표값을 각 랜드마크 오브젝트에 적용하고, LineRenderer를 이용해 손의 움직임을 표현한다.

## Demo

<p align="center">
  <img src="Image_Data/Hand_Tracking00.PNG" alt="Hand tracking with an open hand" width="720">
  <br>
  <img src="Image_Data/Hand_Tracking01.PNG" alt="Hand tracking with a different hand gesture" width="720">
  <br>
  <sub>MediaPipe 손 랜드마크 추적 및 Unity 시각화 결과</sub>
</p>

## Repository Structure

```text
Hand_Tracking/
├── Mosion_Recognition/
│   └── Hand_Tracking.py
├── Unity_Motion_Tracking/
│   ├── UdpReceiver.cs
│   └── Line_Tracking.cs
├── Image_Data/
└── README.md
```
