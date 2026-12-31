# 56초짜리 4K 영상이 522MB라니

2026년 12월 31일 · 윈도우에서 해 본 사진과 동영상 압축 실험

마음 같아선 5TB짜리 SSD를 하나 사서 찍어 둔 사진과 영상을 몽땅 옮기고 싶다. 그런데 SSD 가격을 보고 나면 다시 사진 폴더를 열게 된다. 지울 만한 게 있나 싶어서다.

소니 α7R IV와 α7C로 찍은 RAW 파일에 JPEG, 동영상까지 쌓여 있으니 용량이 클 만도 하다. 그래도 막상 하나씩 열어 보면 지우기가 아깝다. 결국 이번에도 파일을 지우는 대신 크기를 줄여 보기로 했다.

오늘은 그중에서도 동영상 압축에 집중했다. 사진은 예전부터 Caesium으로 줄여 왔는데, 영상은 어떤 프로그램을 쓰면 좋을지 몰라 AI에게 먼저 물어봤다.

처음에 떠올린 건 무손실 압축이었다. 그런데 갤럭시 S22+로 찍은 4K 영상을 [MediaInfo](https://mediaarea.net/MediaInfo)로 열어 보니 이미 H.265로 압축돼 있었다. 그래서 궁금해졌다. **약간의 손실을 허용하되 내 눈에 차이가 잘 보이지 않는 선까지 줄이면, 이 영상은 얼마나 작아질까?**

## 같은 영상, 같은 4K, 다른 파일 크기

56초짜리 영상 한 편이 522.4MB였다. [HandBrake](https://handbrake.fr/)로 해상도와 길이를 유지해 다시 ENC하니 **H.265는 137.5MB, AV1은 58.4MB**가 됐다. 원본보다 각각 약 74%, 89% 줄었다.

파일 크기는 이렇게 숫자로 비교할 수 있었다. 화질이 얼마나 달라졌는지는 이번 실험만으로 판단하기 어려웠다.

원본은 3840×2160 해상도에 초당 약 29.75프레임으로 촬영한 8비트 HEVC(H.265) 영상이다. 영상만 따지면 Bitrate는 76.6Mbps였고, 오디오 등을 포함하면 avg 78.3Mbps였다.

처음에는 앞부분 30초만 잘라 avg Bitrate를 지정했다. 그다음에는 영상 전체를 대상으로 NVIDIA의 H.265 ENC(NVENC)와 AV1 ENC에서 각각 품질 값을 지정해 봤다.

| Set | 길이 | 크기 | avg 총 Bitrate |
| --- | --- | ---: | ---: |
| 원본 (HEVC) | 56초 | 522.4MB | 78.3Mbps |
| H.265, avg Bitrate 지정 | 앞 30초 | 125.4MB | 35.1Mbps |
| H.265, avg 20Mbps | 앞 30초 | 73.7MB | 20.6Mbps |
| H.265 NVENC CQ 22, 4K | 전체 | 137.5MB | 20.2Mbps |
| H.265 NVENC CQ 22, 해상도 축소 추정 | 전체 | 46.9MB | 6.9Mbps |
| AV1 RF 22, 4K | 전체 | 58.4MB | 8.6Mbps |
| AV1 RF 22, 해상도 축소 추정 | 전체 | 14.7MB | 2.2Mbps |

가장 작은 파일은 14.7MB였다. 다만 이 파일과 46.9MB짜리 파일은 ENC 과정에서 해상도까지 낮아진 것으로 보인다. 정확한 해상도를 기록해 두지 않아 두 파일 모두 위의 절감률 계산에서 제외했다.

### CQ 22와 RF 22는 화질이 같을까?

표를 다시 보니 두 설정에 공통으로 들어간 ‘22’가 눈에 걸렸다. 둘 다 22라면 같은 화질에서 AV1이 용량을 절반 이하로 줄였다고 봐도 될까?

그렇게 해석하기는 어렵다. avg Bitrate를 20Mbps로 정하면 ENC는 초당 avg 20메가비트를 쓰도록 데이터를 배분한다. 반면 CQ나 RF로 품질을 지정하면 장면이 얼마나 복잡한지에 따라 필요한 데이터양이 달라진다. 게다가 **ENC마다 품질을 나타내는 척도가 달라서 같은 22라도 화질이 같다는 뜻은 아니다.**

이번에는 같은 장면을 여러 번 돌려 봤지만 화질 점수를 따로 측정하지 않았고, 오디오 설정도 파일별로 대조하지 않았다. 89%라는 숫자는 이 영상에 AV1 RF 22를 적용했을 때의 결과다.

## 갤럭시 S21에서 되던 미리보기가 S22+에서는 안 됐다

용량만 보면 58.4MB짜리 AV1 파일이 가장 매력적이었다. 그런데 삼성 갤러리 앱의 동영상 미리보기에서 뜻밖의 차이가 있었다. **국내판 갤럭시 S21에서는 AV1 영상의 미리보기가 재생됐는데, 한 세대 뒤에 나온 S22+에서는 재생되지 않았다.**

두 기기에 들어간 칩을 보면 실마리가 보인다. 국내판 S21에 탑재된 [엑시노스 2100](https://image.semiconductor.samsung.com/content/samsung/p6/etc/exynos/file/solution/MobileProcessor-2100.pdf)은 AV1을 HW로 DEC할 수 있다. 반면 국내판 S22+에 들어간 [스냅드래곤 8 Gen 1](https://arstechnica.com/gadgets/2022/02/report-qualcomm-will-support-av1-video-codec-in-2023/)에는 AV1 전용 디코더가 없다.

그렇다고 S22+에서 AV1 영상을 아예 볼 수 없는 건 아니다. SW DEC을 지원하는 플레이어로 열어 볼 수 있다. 다만 영상을 찾을 때마다 갤러리에서 바로 미리 볼 수 있느냐는 내게 꽤 큰 차이다.

### 다른 기기에서는 어떨까?

아래 표는 칩이 AV1 영상을 HW로 DEC할 수 있는지를 정리한 것이다. 기본 앱에서 미리보기까지 되는지는 앱과 운영체제 버전에 따라 달라질 수 있다.

<<<<<<< HEAD
| 기기 | 탑재 칩 | AV1 HW DEC |
=======
| 기기 | 탑재 칩 | AV1 HW DCODE |
>>>>>>> 4fa429e20db5f2d0c53ac4ab251f7b0316e86ec7
| --- | --- | --- |
| [갤럭시 북6 울트라](https://www.samsung.com/us/computers/galaxy-book/galaxy-book6-ultra/) | [인텔 코어 Ultra X7 358H](https://www.intel.com/content/www/us/en/products/sku/245527/intel-core-ultra-x7-processor-358h-18m-cache-up-to-4-80-ghz/specifications.html) 모델 기준 | 지원 |
| 맥북 | [Apple M1](https://www.apple.com/newsroom/2023/10/apple-unveils-m3-m3-pro-and-m3-max-the-most-advanced-chips-for-a-personal-computer/) | 미지원 |
| 아이폰 16 프로 | [A18 Pro](https://apple-silicon.eustasy.org/devices/iphone/16/pro/) | 지원 |
| 갤럭시 S21 (Kor) | 엑시노스 2100 | 지원 |
| 갤럭시 S22+ (Kor) | 스냅드래곤 8 Gen 1 | 미지원 |

### PC에서 AV1으로 변환할 때는?

영상을 재생할 때는 DEC 성능이 중요하지만, HandBrake로 파일을 만들 때는 ENC을 어느 장치가 맡는지도 살펴봐야 한다.

| 코덱 | RTX 3060 HW enc | RTX 3060 HW DEC | CPU SW ENC 예시 |
| --- | --- | --- | --- |
| H.264 / AVC | 지원 | 지원 | x264 |
| H.265 / HEVC | 지원 | 지원 | x265 |
| AV1 | 미지원 | 지원 | SVT-AV1 |

RTX 3060은 AV1 영상을 재생할 때는 쓸 수 있지만, AV1으로 ENC할 때는 쓸 수 없다. HandBrake에서 SVT-AV1을 고르면 CPU가 이 작업을 맡는다.

그래서 S22+에서 자주 찾아볼 영상은 **H.265 NVENC CQ 22**부터 시험해 보려 한다. AV1은 갤러리 미리보기가 필요 없는 보관용 영상부터 고려할 생각이다.

참고 자료 · [RTX 30 시리즈와 AV1 ENC](https://developer.nvidia.com/blog/improving-video-quality-and-performance-with-av1-and-nvidia-ada-lovelace-architecture) · [Snapdragon과 AV1 지원 시점](https://arstechnica.com/gadgets/2022/02/report-qualcomm-will-support-av1-video-codec-in-2023/)

## 사진 폴더는 얼마나 줄었을까?

아쉽게도 사진은 얼마나 줄었는지 모른다. 예전부터 JPEG를 [Caesium](https://saerasoft.com/)에 한꺼번에 넣고 품질을 조절해 왔는데, 정작 원본 폴더가 얼마나 컸는지 적어 두지 않고 지워 버렸다. 꽤 많이 줄었다는 기억만 남았다.

JPEG는 품질 80 안팎에서 몇 장만 먼저 변환해 원본과 확대 비교하는 편이 좋겠다. 설정을 바꿔 다시 시험할 때는 매번 원본에서 시작해야 손실이 누적되지 않는다.

소니 카메라의 RAW 파일인 ARW는 조금 더 신중하게 다루려 한다. 아직 직접 써 보지는 않았지만, [Adobe DNG Converter](https://helpx.adobe.com/camera-raw/desktop/dng-and-file-formats/digital-negative.html)로 지원되는 RAW 파일을 무손실 압축 DNG로 변환할 수 있다. 이미 압축된 RAW라면 용량이 더 줄어든다는 보장은 없다.

여기서 특히 신경 쓰이는 건 ‘무손실’의 의미다. **무손실 DNG로 저장해도 원래의 ARW 파일까지 그대로 복원할 수 있는 건 아니다.** ARW 자체를 남기려면 별도로 보관하거나 변환할 때 원본을 DNG에 포함해야 한다. 원본을 포함하면 그만큼 파일이 커진다.

## 파일 형식별 압축 도구와 사용법

### 직접 써 본 도구

| 형식 | 사용 방법 | 도구 |
| --- | --- | --- |
| JPEG | 품질 80 안팎에서 시작해 확대해 비교한다. 여러 번 다시 저장하지 않는다. | [Caesium](https://saerasoft.com/) |
| MP4 | 휴대폰에서 자주 볼 영상은 H.265로, 용량을 더 줄이고 싶은 영상은 AV1로 짧게 시험한다. | [HandBrake](https://handbrake.fr/) |
| MP4 | 변환 전에 코덱, 해상도, 프레임률, Bitrate를 확인한다. | [MediaInfo](https://mediaarea.net/MediaInfo) |

### 아직 써 보지 않은 방법

| 형식 | 사용 방법 | 도구 |
| --- | --- | --- |
| JPEG | 브라우저에서 결과를 보며 품질을 조절할 수 있다. | [Squoosh](https://squoosh.app/) |
| PNG | 글자와 선이 뭉개지지 않게 하려면 무손실로 압축한다. | [oxipng](https://github.com/oxipng/oxipng), Caesium |
| HEIC | 이미 압축 효율이 높다. 호환성 문제가 없으면 그대로 둔다. | 변환하지 않음 |
| MP4 | 명령줄에서 코덱과 품질을 지정해 변환한다. | [FFmpeg](https://ffmpeg.org/) |
| MP4 | 원본과 변환본의 길이, 해상도, 코덱을 명령어로 뽑아 비교한다. | [ffprobe](https://ffmpeg.org/ffprobe.html) |
| MP4 | 재ENC 없이 영상 앞뒤의 불필요한 부분을 잘라 낸다. 자르는 위치는 키프레임에 따라 조금 어긋날 수 있다. | [LosslessCut](https://github.com/mifi/lossless-cut) |
| MP4 | 목표 화질 점수(VMAF)를 정하면 샘플을 ENC해 보며 CRF 값을 찾아 준다. | [ab-av1](https://github.com/alexheretic/ab-av1) |
| MP4 | 변환 후 촬영 날짜 같은 메타데이터가 남았는지 확인하고 복사한다. | [ExifTool](https://exiftool.org/) |
| RAW(ARW 등) | 손실 압축은 피한다. 필요하면 무손실 DNG로 변환한다. | [Adobe DNG Converter](https://helpx.adobe.com/camera-raw/desktop/dng-and-file-formats/digital-negative.html) |
| 음원 | 무손실 음원은 FLAC으로 보관하고, 공유할 때는 AAC나 Opus로 변환한다. | [FFmpeg](https://ffmpeg.org/) |

## 다음에는 원본을 지우기 전에

사진 폴더를 정리할 때 놓친 건 압축 전 용량이었고, 이번 영상 실험에서 놓친 건 일부 변환본의 해상도였다. 다음에는 폴더 전체를 변환하기 전에 영상 한 편으로 먼저 시험해 보려 한다.

1. 움직이는 머리카락과 어두운 배경이 잘 보이는 30초 구간을 고른다.
2. 해상도와 오디오 설정을 고정하고 같은 구간을 H.265와 AV1으로 각각 ENC한다.
3. 원본과 변환본의 크기를 기록하고, ffprobe로 길이와 해상도, 코덱을 확인한다.
4. 같은 프레임을 확대해 머리카락이 뭉개지거나 어두운 배경에 띠가 생기는지 살핀다.
5. 휴대폰에서 평소처럼 재생해 보고, 원본을 백업한 뒤에 폴더를 정리한다.

처음에는 522MB를 어디까지 줄일 수 있을지가 궁금했다. 이제는 137MB짜리 영상과 58MB짜리 영상을 휴대폰에서 번갈아 틀어 보고 싶다. 평소처럼 영상을 볼 때도 그 차이가 눈에 띄는지 궁금해서다.
