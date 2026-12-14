# 서리와 이야기 (Frost & Fable) 한국어판

눈 내리는 크리스마스 마을에서 스케이트와 썰매를 타고, 핫초코 카페·선물 가게·겨울 빵집을 찾아가는 비공식 한국어판입니다. 화면 안내, 목적지, 상점 메뉴판과 영상 자막을 한국어로 바꿨습니다.

![서리와 이야기 오프닝 — 오로라 아래 크리스마스 마을](docs/thumbnail.jpg)

[한국어판 플레이](https://sigco3111.github.io/frost-and-fable-ko/)

## 주요 특징

- 등불이 켜진 3D 크리스마스 마을을 스케이트·걷기·썰매로 자유롭게 돌아다니는 탐험 게임
- 핫초코 카페·선물 가게·겨울 빵집 실내 입장과 상호작용, 별 조각 16개 수집
- 오프닝 영상과 음악에 맞춘 시연 영상(녹화용 화면 숨기기·자막 설정 포함)
- 걷기·달리기·앉기·머그 들기·손 녹이기 등 캐릭터 동작은 원작 애니메이션 클립을 이식해 자연스럽게 재현

## 조작

- 데스크톱 Chrome·Edge 등 WebGL 2.0과 하드웨어 가속을 지원하는 브라우저를 권장합니다. 처음에는 마을과 그래픽을 준비하느라 시간이 걸릴 수 있습니다.
- `Esc`: 오프닝 건너뛰기, `WASD` 또는 방향키: 이동, `E`: 상호작용, `G`: 목적지, `V`: 카메라 변경.
- 카페는 `목적지 → 핫초코 카페 → 입장`으로 찾아갈 수 있습니다. 렌더링이 느리면 화질 설정에서 `성능`을 선택하세요.

## 실행 화면

![게임 로딩 화면 — 서리와 이야기](docs/screenshot-1.jpg)

![빙상장에서 몸을 푸는 스케이터](docs/screenshot-2.jpg)

## 설치와 실행

정적 파일로 된 단일 페이지 빌드라 별도 서버 없이 동작합니다.

```
git clone https://github.com/sigco3111/frost-and-fable-ko.git
cd frost-and-fable-ko
python3 -m http.server 8000    # 또는 npx serve .
```

브라우저에서 `http://localhost:8000/`을 열면 `index.html`이 `1-index.html`로 연결됩니다. GitHub Pages 배포는 저장소 Settings → Pages에서 main 브랜치 루트를 선택하면 됩니다.

## 기술 메모

- Three.js + Vite로 빌드한 단일 HTML(약 2MB)에 모델·텍스처·음악·글꼴을 모두 담은 구조입니다.
- 원본 스케이터 GLB와 의상 텍스처는 포함하지 않고, [Kenney Animated Characters Protagonists](https://kenney.nl/assets/animated-characters-protagonists)의 CC0 모델에 새 스케이트, 의상 배색과 스케이팅 리그를 적용했습니다.
- 스케이팅 동작은 게임에 있던 코드 기반 애니메이션을 사용하고, 걷기·빠른 걷기·앉기·머그 들기·손 녹이기·뒷걸음·점프·착지·idle은 원작의 애니메이션 클립을 이 모델의 뼈대에 맞게 변환해 넣었습니다(2026-12-14 이식, A포즈 수정).
- 한글 글꼴은 Noto Sans KR(SIL OFL 1.1)을 사용합니다.

## 검증 범위와 한계

- 배포 주소의 200 응답과 배포된 `1-index.html`의 SHA-256이 커밋 `5f7ea6b`와 일치함을 확인했습니다.
- 로딩 화면, HUD, 게임 내 안내 문구의 한글 표시와 스케이트·워밍업 등 게임 상태 동작을 확인했고, 위 캡처들은 실제 실행 화면입니다.
- 엔딩까지의 전체 플레이와 모바일 터치 입력은 검증하지 않았습니다.

## 원작과 출처

- 원작: [souranyp-stack/frost-and-fable](https://github.com/souranyp-stack/frost-and-fable), 기준 커밋 `28a1f711f574e78626c19b437942fc1d79d610f5`. 원작의 재배포 라이선스는 확인되지 않았으며 원작 권리는 원작자에게 있습니다.
- [Kenney 모델 고지](3-KENNEY-LICENSE.txt) · [Noto Sans KR 글꼴 고지(SIL OFL 1.1)](4-OFL-NotoSansKR.txt)
