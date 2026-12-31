# 4K 영상 압축 실험 · H.265 CQ 22는 46MB, AV1은 14.6MB

2026년 12월 31일 · 윈도우에서 해 본 사진과 동영상 압축 실험

사진을 정리할 때는 JPEG를 [Caesium](https://saerasoft.com/)에 한꺼번에 넣고 품질을 조절하곤 했다. 그러다 동영상 폴더를 보고 궁금해졌다. **내 눈에 별 차이가 없어 보이는 선에서 영상은 얼마나 작아질까?**

## D 드라이브에 원본을 두고 C 드라이브에서 비교하기

윈도우 PC에서 D 드라이브의 원본을 열고, 변환본은 사용자 동영상 폴더(`%USERPROFILE%\Videos`)에 모았다. 코덱과 화질 설정을 바꿔 가며 같은 장면을 반복해서 틀어 봤다.

먼저 [MediaInfo](https://mediaarea.net/MediaInfo)로 첫 원본을 열어 봤다. 3840×2160, 초당 약 29.75프레임, 8비트 HEVC에 영상 비트레이트가 76.6Mbps였다. 이미 H.265였다. 같은 코덱으로 다시 저장해도 작아질까?

[HandBrake](https://handbrake.fr/)에서 먼저 평균 비트레이트를 정해 보고, 다음에는 NVIDIA 인코더에서 품질을 지정해 봤다. 마지막으로 AV1까지 돌렸다.

| 변환 설정 | 기록한 파일 크기 |
| --- | ---: |
| H.265 · 평균 40Mbps | 약 125MB |
| H.265 · 평균 22Mbps | 약 73MB |
| H.265 · NVENC CQ 22 | 약 46MB |
| AV1 · 세부 품질 설정 미기록 | 약 14.6MB |

제일 헷갈렸던 건 **22라는 숫자가 두 번 나왔다는 것**이다. 22Mbps는 초당 쓸 데이터양을 정한다. CQ 22는 목표 품질을 정하고 장면에 따라 데이터양이 달라진다. HandBrake에서 RF를 찾다가 내가 선택한 인코더가 NVENC라는 걸 확인했다. x265의 RF와 NVENC의 CQ도 숫자만으로 일대일 비교할 수 없다.

AV1 결과는 46MB짜리보다 약 68% 작았다. 다만 125MB도 변환본이고, 위 숫자는 당시 구두로 기록한 값이다. 구간 길이와 오디오 설정이 모두 같았는지 재확인하지 못했고 화질 점수도 측정하지 않았다. 이 차이만으로 AV1이 같은 화질에서 68% 절약된다고 결론 내릴 수는 없다.

## RTX 3060으로 AV1을 볼 수 있는데 왜 만들 수는 없을까?

내 PC에서 영상을 재생하는 기능과 압축 파일을 만드는 기능의 차이가 여기서 드러났다. 휴대폰은 국내판 갤럭시 S22+ 기준이다.

| 코덱 | RTX 3060 하드웨어 인코딩 | RTX 3060 하드웨어 디코딩 | CPU 소프트웨어 인코더 예시 | S22+ 하드웨어 디코딩 |
| --- | --- | --- | --- | --- |
| H.264 / AVC | 지원 | 지원 | x264 | 지원 |
| H.265 / HEVC | 지원 | 지원 | x265 | 지원 |
| AV1 | 미지원 | 지원 | SVT-AV1 | 미지원 |

일반적인 영상 형식 기준이다. 데스크톱 CPU 모델은 기록에 남지 않았다. HandBrake에서 AV1(SVT-AV1)을 선택하면 CPU가 인코딩을 맡는다. S22+의 Snapdragon 8 Gen 1에는 AV1 전용 디코더가 없어 앱에 따라 소프트웨어로 재생할 수 있다. 4K에서 끊김이나 배터리 소모는 별도로 확인해야 한다.

그래서 내 폰에서 자주 볼 영상은 우선 H.265 CQ 22로 시험하고, AV1은 같은 장면을 폰에 옮겨 재생해 본 뒤 보관용으로 쓸지 결정하려 한다.

## 사진 폴더는 얼마나 줄었을까?

`C:\사진정리`는 이미 원본을 지워서 정확한 전후 용량을 대조할 수 없다. 기억으로는 절반 넘게 줄었던 것 같기도 하고, 3분의 1 정도를 절약했던 것 같기도 하다. 이 폴더의 수치는 압축 성능 비교에서 빼기로 했다.

JPEG에는 기존에 쓰던 Caesium이 편했다. 카메라 RAW, 특히 소니 ARW에는 [Adobe DNG Converter](https://helpx.adobe.com/camera-raw/desktop/dng-and-file-formats/digital-negative.html)라는 선택지도 있었다. 지원되는 RAW를 무손실 압축 DNG로 변환할 수 있다. 이미 압축된 RAW나 DNG라면 더 작아진다는 보장은 없다. 무손실 DNG에서도 원래 ARW 파일 자체를 그대로 복원하려면 원본을 별도로 보관하거나 변환 시 원본 포함 옵션을 써야 한다. 후자는 용량이 커진다.

## 다음에는 원본을 지우기 전에

오픈소스 도구인 MediaInfo로 원본 정보를 보고 HandBrake로 변환했다. 다음 비교 때는 [FFmpeg](https://ffmpeg.org/)에 포함된 ffprobe로 길이와 코덱도 함께 남기려고 작은 스크립트를 덧붙였다. Python 3와 ffprobe가 필요하다.

```sh
python3 compare.py original.mp4 hevc.mp4 av1.mp4
```

같은 30초 구간에 해상도와 오디오를 고정하고, 어두운 배경의 계조와 움직이는 머리카락을 확대해 본다. 마지막으로 폰에서 재생해 보고 원본은 백업한다.

[RTX 30 시리즈와 AV1 인코딩](https://developer.nvidia.com/blog/improving-video-quality-and-performance-with-av1-and-nvidia-ada-lovelace-architecture) · [Snapdragon과 AV1 지원 시점](https://arstechnica.com/gadgets/2022/02/report-qualcomm-will-support-av1-video-codec-in-2023/)
