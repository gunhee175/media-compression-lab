# 미디어 무손실/고품질 압축법 총정리 

2026년 12월 31일 · 윈도우에서 해 본 사진과 동영상 압축 실험

## 문제상황
요즘 스토리지 비용이 너무 비싸다. 맘같아선 그냥 5tb ssd 사서 다 때려박고 싶은데, 돈이없다. 무손실 압축이 눈에 들어왔다. 나의 저장 강박증을 해소해주면서 합리적인 수준의 용량으로 파일을 보관할수있는 환상적인 방법은 없을지 생각하게된다.

또 내가 가진 a7r4,a7c 에서 raw파일, 영상, 이미지 모두 말이안되게 크다. 이거 다 어떻게 저장하겠나..

## Overview

### 써 본 것

| File | How | Tool |
| --- | --- | --- |
| JPEG | 품질 80 안팎에서 시작해 확대해 비교한다. 여러 번 다시 저장하지 않는다. | [Caesium](https://saerasoft.com/) |
| HEIC | 이미 압축 효율이 높다. 호환성 문제가 없으면 그대로 둔다. | 변환하지 않음 |
| mp4 | 폰에서 자주 볼 것은 H.265, 용량이 우선이면 AV1. 짧은 구간으로 먼저 시험한다. | [HandBrake](https://handbrake.fr/) |
| mp4 | 변환 전에 코덱, 해상도, 프레임, 비트레이트를 확인한다. | [MediaInfo](https://mediaarea.net/MediaInfo) |

### 안 써 본 것

| File | How | Tool |
| --- | --- | --- |
| JPEG | 브라우저에서 결과를 보며 품질을 조절할 수 있다. | [Squoosh](https://squoosh.app/) |
| PNG | 글자와 선이 뭉개지지 않게 하려면 무손실로 줄이면 된다. | [oxipng](https://github.com/oxipng/oxipng), Caesium |
| mp4 | HandBrake 없이 직접 변환할 때의 선택지. | [FFmpeg](https://ffmpeg.org/) (단독 사용) |
| mp4 | 원본과 변환본의 길이, 해상도, 코덱을 명령어로 뽑아 비교한다. | [ffprobe](https://ffmpeg.org/ffprobe.html) |
| mp4 | 필요 없는 앞뒤 구간은 재인코딩 없이 잘라 화질 손실 없이 줄인다. 자르는 위치는 키프레임에 따라 조금 어긋날 수 있다. | [LosslessCut](https://github.com/mifi/lossless-cut) |
| mp4 | 목표 화질 점수(VMAF)를 정하면 샘플을 인코딩해 보며 CRF 값을 찾아 준다. | [ab-av1](https://github.com/alexheretic/ab-av1) |
| mp4 | 변환 후 촬영 날짜 같은 메타데이터가 남았는지 확인하고 복사한다. | [ExifTool](https://exiftool.org/) |
| RAW,ARW | 손실 압축은 피한다. 필요하면 무손실 DNG로 변환한다. | [Adobe DNG Converter](https://helpx.adobe.com/camera-raw/desktop/dng-and-file-formats/digital-negative.html) |
| 음원 | 보관용 무손실 원본(WAV 등)은 FLAC, 공유용은 AAC나 Opus. | FFmpeg (단독 사용) |

어떤 파일이든 먼저 [MediaInfo](https://mediaarea.net/MediaInfo)나 ffprobe로 코덱, 해상도, 비트레이트를 확인한다. 그다음 몇 장이나 30초 정도만 변환해서 실제로 볼 기기로 비교해 본다. 원본은 결과를 확인하고 백업한 뒤에 지운다.

## 시작은 이랬다

사진을 정리할 때는 JPEG를 [Caesium](https://saerasoft.com/)에 한꺼번에 넣고 품질을 조절하곤 했다. 그러다 동영상 폴더를 보고 궁금해졌다. 내 눈에 별 차이가 없어 보이는 선에서 영상은 얼마나 작아질까?

## D 드라이브에 원본을 두고 C 드라이브에서 비교하기

윈도우 PC에서 D 드라이브의 원본을 열고, 변환본은 동영상 폴더에 모았다. 코덱과 화질 설정을 바꿔 가며 같은 장면을 반복해서 틀어 봤다.

원본은 갤럭시 S22+로 찍은 56초짜리 4K 영상이다. [MediaInfo](https://mediaarea.net/MediaInfo)로 열어 보니 3840×2160, 초당 약 29.75프레임, 8비트 HEVC에 영상 비트레이트가 76.6Mbps였고 크기는 약 522MB였다. 이미 H.265였다. 같은 코덱으로 다시 저장해도 작아질까?

[HandBrake](https://handbrake.fr/)에서 먼저 평균 비트레이트를 정해 보고, 다음에는 NVIDIA 인코더에서 품질을 지정해 봤다. 마지막으로 AV1까지 돌렸다.

| 설정 | 길이 | 크기 | 평균 총 비트레이트 |
| --- | --- | ---: | ---: |
| 원본 (HEVC) | 56초 | 522.4MB | 78.3Mbps |
| H.265, 평균 비트레이트 지정 | 앞 30초 | 125.4MB | 35.1Mbps |
| H.265, 평균 20Mbps | 앞 30초 | 73.7MB | 20.6Mbps |
| H.265 NVENC CQ 22, 4K | 전체 | 137.5MB | 20.2Mbps |
| H.265 NVENC CQ 22, 해상도 낮춤(추정) | 전체 | 46.9MB | 6.9Mbps |
| AV1 RF 22, 4K | 전체 | 58.4MB | 8.6Mbps |
| AV1 RF 22, 해상도 낮춤(추정) | 전체 | 14.7MB | 2.2Mbps |

4K를 유지한 전체 길이 변환본을 보면 H.265 CQ 22는 원본보다 74%, AV1 RF 22는 89% 작아졌다. 46.9MB와 14.7MB짜리는 1080p 같은 낮은 해상도로 줄어서 인코딩된 것 같아 원본과 바로 비교하기 어렵다.

처음에는 22라는 숫자가 헷갈렸다. 평균 비트레이트의 Mbps는 초당 쓸 데이터양이고, CQ 22와 RF 22는 목표 화질이라 장면에 따라 데이터양이 달라진다. CQ와 RF도 서로 다른 기준이라 숫자가 같다고 화질이 같은 건 아니다. 화질 점수를 재거나 해상도와 오디오 설정을 ffprobe로 맞춰 보지는 않았으니, AV1이 항상 이만큼 작다고 말할 수는 없다.

## RTX 3060으로 AV1을 볼 수 있는데 왜 만들 수는 없을까?

재생할 수 있다고 해서 만들 수도 있는 건 아니었다. 휴대폰은 국내판 갤럭시 S22+ 기준이다.

| 코덱 | RTX 3060 하드웨어 인코딩 | RTX 3060 하드웨어 디코딩 | CPU 소프트웨어 인코더 예시 | S22+ 하드웨어 디코딩 |
| --- | --- | --- | --- | --- |
| H.264 / AVC | 지원 | 지원 | x264 | 지원 |
| H.265 / HEVC | 지원 | 지원 | x265 | 지원 |
| AV1 | 미지원 | 지원 | SVT-AV1 | 미지원 |

일반적인 영상 형식 기준이다. HandBrake에서 AV1(SVT-AV1)을 선택하면 CPU가 인코딩을 맡는다. S22+의 Snapdragon 8 Gen 1에는 AV1 전용 디코더가 없어 앱에 따라 소프트웨어로 재생할 수 있다. 4K에서 끊김이나 배터리 소모는 별도로 확인해야 한다.

그래서 내 폰에서 자주 볼 영상은 우선 H.265 CQ 22로 시험하고, AV1은 같은 장면을 폰에 옮겨 재생해 본 뒤 보관용으로 쓸지 결정하려 한다.

## 사진 폴더는 얼마나 줄었을까?

예전에 정리한 사진 폴더는 원본을 이미 지워서 전후 용량을 비교할 수 없다. 기억으로는 절반 넘게 줄었던 것 같기도 하고, 3분의 1 정도를 절약했던 것 같기도 하다. 그래서 사진 쪽 수치는 비교에서 뺐다.

JPEG에는 기존에 쓰던 Caesium이 편했다. 카메라 RAW, 특히 소니 ARW에는 [Adobe DNG Converter](https://helpx.adobe.com/camera-raw/desktop/dng-and-file-formats/digital-negative.html)라는 선택지도 있었다. 직접 써 보지는 않았다. 지원되는 RAW를 무손실 압축 DNG로 변환할 수 있다. 이미 압축된 RAW나 DNG라면 더 작아진다는 보장은 없다. 무손실 DNG에서도 원래 ARW 파일 자체를 그대로 복원하려면 원본을 별도로 보관하거나 변환 시 원본 포함 옵션을 써야 한다. 후자는 용량이 커진다.

## 다음에는 원본을 지우기 전에

다음에는 ffprobe로 길이, 해상도, 코덱을 같이 적어 둘 생각이다. 같은 30초 구간을 해상도와 오디오를 고정해서 변환하고, 어두운 배경의 계조와 움직이는 머리카락을 확대해 본다. 마지막으로 폰에서 재생해 보고 원본은 백업한다.

[RTX 30 시리즈와 AV1 인코딩](https://developer.nvidia.com/blog/improving-video-quality-and-performance-with-av1-and-nvidia-ada-lovelace-architecture) · [Snapdragon과 AV1 지원 시점](https://arstechnica.com/gadgets/2022/02/report-qualcomm-will-support-av1-video-codec-in-2023/)
