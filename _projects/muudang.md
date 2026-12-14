---
title: "무우당"
order: 0
date: 2026-12-13
cover: /assets/projects/muudang/cover.jpg
clip: /assets/projects/muudang/clip.mp4
clip_poster: /assets/projects/muudang/cover.jpg
clip_bg: "#292334"
gallery:
  - src: /assets/projects/muudang/memory.webp
    caption: "블랙박스에 남은 기억"
  - src: /assets/projects/muudang/verdict.webp
    caption: "점괘가 끝나면 밝혀지는 진실"
summary: "점집에 불려 온 유령이 되어 물건에 남은 기억을 읽고 무당에게 전할 단서를 고르는 2D 추리 게임"
kind: "PC 게임 · macOS (Apple Silicon)"
period: "2026.12.12 ~ 12.13"
team: "2인 게임잼"
role: "클라이언트 개발, 픽셀아트 변환 도구 제작"
role_short: "2인 · 클라이언트 개발, 제작 도구 개발"
contribution:
  - ["게임 진행", "점집 의뢰 대화, 장소 탐색과 제한 시간, 에피소드 데이터 구성"]
  - ["카드 연출", "기억 카드의 홀로그램 효과, 점괘 결과 공개와 한글 가독성 개선"]
  - ["제작 도구", "AI로 생성한 이미지의 픽셀 격자를 복원하는 Python 스크립트"]
stack: ["Unity 6 (URP 2D)", "C#", "Python"]
links:
  github: https://github.com/HelloNobb/Muudang
  video: /assets/projects/muudang/demo.mp4
  video_label: "1분 영상"
  macos: https://github.com/HelloNobb/Muudang/releases/tag/v0.1.0-demo
---

## 핵심 성과

#### 1. 기억과 진실을 한 장의 카드로 비교하는 연출

블랙박스에는 조수석에 놓인 흰 가방에 커피가 쏟아지자 남편이 놀라는 장면이 찍혔습니다. 누구의 가방이었을까요?

플레이어는 기억을 읽을 때마다 영적 능력을 소모합니다. 제한된 시간 안에 어디를 조사하고 어떤 장면을 무당에게 전할지 결정해야 합니다. 점괘가 끝난 뒤에는 **내가 본 장면과 실제 사정**을 바로 비교할 수 있도록 카드를 설계했습니다.

제출한 순서대로 카드를 한 장씩 띄우고, 효과음에 맞춰 뒤집으면서 물건 그림과 정답·오답, 그 이유를 공개합니다. 공개가 끝난 카드도 클릭하면 앞뒷면을 오가며 처음 읽은 문구를 다시 확인할 수 있습니다.

#### 2. 결과 화면에서 작아진 카드의 한글 가독성 개선

탐색할 때 한 장씩 보던 카드를 결과 화면에서는 최대 세 장까지 나란히 보여 줍니다. 기존 카드 프리팹을 **2/3 크기**로 줄여 배치하자 작은 한글의 획이 뭉개졌습니다.

카드 그림에만 홀로그램이 기울어지는 효과를 남기고, 제목과 설명은 별도 레이어로 분리했습니다. 이 레이어에 부모 배율의 역수인 **1.5배**를 적용해 축소를 상쇄했습니다. 덕분에 카드 크기와 독립적으로 설명 글자를 10px로 지정하고 줄 간격을 조절할 수 있었습니다.

[결과 카드 생성 코드](https://github.com/HelloNobb/Muudang/blob/main/Assets/B_Result/Editor/BVerdictCardBuilder.cs#L17-L32)

#### 3. 픽셀아트의 불규칙한 격자를 복원하는 도구 제작

AI로 생성한 픽셀아트는 한 칸의 너비가 이미지 안에서도 조금씩 달라서, 일괄 축소하면 캐릭터의 윤곽선이 끊기거나 굵어졌습니다.

Python과 NumPy로 가로·세로 방향의 색상 변화가 반복되는 간격을 구했습니다. 이 간격으로 다음 경계의 위치를 예측하고, 주변에서 색상 차이가 가장 큰 지점으로 경계를 옮겼습니다. 각 칸 안쪽의 색상 중간값을 한 픽셀로 저장하고 배경을 투명하게 처리해 게임에 쓸 스프라이트를 만들었습니다.

[픽셀 격자 복원 코드](https://github.com/HelloNobb/Muudang/blob/main/ArtSource/pixelgrid.py)
