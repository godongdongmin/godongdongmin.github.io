# Dongmin Go — CV & Academic Homepage

CV와 홈페이지를 이 Public 저장소 하나에서 관리합니다.

- 사이트: https://godongdongmin.github.io/
- 공개 CV: [files/Dongmin_Go_CV.pdf](files/Dongmin_Go_CV.pdf)
- 프로필 수정: [source/profile.json](source/profile.json)
- 새 자료를 넣는 곳: [inbox/](inbox/README.md)

## 다른 PC에서 시작하기

```sh
git clone https://github.com/godongdongmin/godongdongmin.github.io.git
cd godongdongmin.github.io
```

필수 환경은 Git, Python 3.9 이상, XeLaTeX입니다. Python 외부 패키지는 필요하지 않습니다.

- **Windows:** Python과 TeX Live를 설치하고 `python --version`, `xelatex --version`이 실행되는지 확인합니다.
- **macOS:** Python 3와 MacTeX를 설치합니다. 아래 명령의 `python`을 `python3`로 바꿔도 됩니다.
- **Ubuntu/Debian:** `sudo apt install python3 texlive-xetex texlive-latex-extra tex-gyre`로 준비할 수 있습니다.

CV는 Times New Roman이 설치되어 있으면 사용하고, 없으면 TeX Gyre Termes를 사용합니다. 후자는 TeX Live/MacTeX의 `tex-gyre` 패키지로 설치할 수 있습니다. 글꼴에 따라 줄바꿈이 달라질 수 있으므로 PDF를 확인합니다. 독점 글꼴 파일은 저장소에 포함하지 않습니다.

## 수정하는 파일

| 파일/폴더 | 용도 |
|---|---|
| `source/profile.json` | 이름·연락처·학력·경력·논문·수상 등 CV/홈페이지 공통 데이터 |
| `source/build.py` | HTML 생성 및 CV LaTeX 레이아웃 |
| `source/research_page.py` | 연구 소개 페이지 내용 |
| `assets/style.css` | 웹사이트 스타일 원본 |
| `assets/portrait.jpg` | 공개 프로필 사진 |
| `assets/myomimetic-poster.jpg` | 공개 영상 포스터 |
| `assets/myomimetic-exosuit/` | 연구 상세 페이지의 공개 그림 8개 (PNG) |
| `files/myomimetic-exosuit-video.mp4` | 공개 연구 영상 |
| `files/myomimetic-sim-to-real.mp4`, `assets/myomimetic-sim-to-real-poster.jpg` | S.1 요약 영상(14초)과 포스터: 홈 Publications 자동재생 썸네일, 연구 상세 Overview |
| `assets/ces-2025-*.jpg` | CES 프로젝트 사진과 영상 포스터 |
| `files/ces-2025-*.mp4` | CES 시연 영상 2개 (H.264/AAC) |
| `inbox/` | 수정에 참고할 자료를 넣는 로컬 작업 공간 |
| `_build/`, `output/` | 생성된 중간 파일과 배포 ZIP; Git에서 제외 |

사진·영상은 위 경로에 한 벌만 관리합니다. `index.html`, `research/myomimetic-exosuit/index.html`, `files/Dongmin_Go_CV.pdf`는 생성 결과이므로 내용 수정은 원본 데이터/스크립트에서 합니다.

상단 Home / Research 메뉴는 각각 `index.html`, `research/index.html`로 이동하며 현재 페이지를 표시합니다. 홈 About Me 첫 문단은 `summary`(현재 업무·석사 연구실)와 `homepage_interest_statement`(문장형 연구 관심사)를 연결하고, 둘째 문단은 `background`(이전 이력)를 사용합니다. Research 페이지의 관심사 목록은 `homepage_interests`에서 관리하며 CV 관심사와 별도입니다. 홈 하단은 Education을 왼쪽에, Experience와 Honors & Awards를 오른쪽에 각각 구분해 표시합니다. 좁은 화면에서는 세 영역이 세로로 이어집니다. 각 영역은 프로필 데이터의 최신순 배열과 기존 날짜 표기를 유지합니다. `role`은 CV의 직무명이며 홈페이지는 `homepage_role`이 있으면 이를 사용합니다. HUROTICS 직무명은 두 곳 모두 Wearable Robotics Software Engineer로 통일합니다. 홈 Publications에서 `home_video`가 있는 원고(S.1)는 항목 아래에 소리 없이 자동 반복 재생되는 영상을 표시하고, 연구 상세 페이지로 연결됩니다. Selected Projects 카드도 `home_video`·`home_poster`가 있으면 사진 대신 짧은 자동재생 영상(`files/*-teaser.mp4`, 소리 없음)을 표시합니다. 연구 이미지·영상·설명은 `source/research_page.py`와 공개 미디어 경로에서 편집합니다.

## 자료를 넣고 반영하기

CV와 홈의 **Selected Projects**는 `source/profile.json`의 `projects`에서 관리합니다. CES 2025 경험은 HUROTICS 재직 이력과 별도 프로젝트로 표시합니다. `projects/ces-2025/index.html`은 사진과 영상이 포함된 생성 페이지이며, 렌더러는 `source/research_page.py`에 있습니다. CV는 한 페이지로 구성하고 프로젝트 상세 페이지로 연결합니다.

AI Sapiens K1 프로젝트는 `projects/ai-sapiens-k1/index.html`에 생성됩니다. 공개 그림과 영상 포스터는 `assets/ai-sapiens-k1/`, 시뮬레이션 영상은 `files/k1-*.mp4`에서 관리합니다. 프로젝트의 `details`는 상세 페이지에, 선택적인 `cv_details`는 1페이지 CV에 사용하며 CV의 프로젝트 제목을 누르면 상세 페이지로 연결됩니다. K1 결과는 동일 5.5시간 예산과 방법별 학습 seed 5개를 사용한 시뮬레이션 비교입니다.

1. 새 자료를 `inbox/awards`, `education`, `photos`, `research`, `references`, `notes` 중 알맞은 폴더에 넣습니다.
2. 자료에서 **공개할 내용만** 골라 `source/profile.json` 등에 반영합니다. 자료를 넣는 것만으로 내용이 자동 변환되지는 않습니다. 편집 도구나 작업자에게 해당 경로와 반영할 내용을 알려주세요.
3. 사진·영상을 공개하려는 경우에만 `assets/` 또는 `files/`의 운영 파일을 교체합니다.

`inbox/`의 폴더 구조와 안내문만 Git에 포함됩니다. **그 안에 넣은 파일은 커밋·푸시·배포 ZIP에 포함되지 않으며 다른 PC로 자동 동기화되지 않습니다.** `.gitignore`는 암호화 기능이 아니므로 비공개 자료에 `git add -f`를 사용하지 않습니다. 필요한 원본 자료는 별도 비공개 전달 수단으로 옮깁니다. 공개 저장소의 `source/profile.json`에는 개인 검토 메모, 인증 정보, 미공개 원고를 넣지 않습니다.

## 빌드·확인·배포

저장소 루트에서 실행합니다.

```sh
git pull --ff-only
# source/profile.json 등 수정
python source/build.py
python source/check.py
```

생성되는 파일은 다음과 같습니다.

- `files/Dongmin_Go_CV.pdf`: Git에 포함되는 최신 CV
- `output/Dongmin_Go_CV.pdf`: 같은 PDF의 로컬 출력 사본
- `_build/Dongmin_Go_CV.tex`: 생성된 LaTeX 원본
- `output/godongdongmin.github.io.zip`: 공개 사이트 파일만 포함한 배포용 ZIP

HTML만 수정하고 기존 PDF를 유지하려면 `python source/build.py --site-only`를 사용합니다. 이 옵션에는 XeLaTeX가 필요하지 않습니다.

생성된 PDF와 `index.html`을 확인한 다음:

```sh
git status --short
git diff
git add source assets files index.html research projects README.md AGENTS.md .gitignore .gitattributes inbox
git diff --cached --stat
git commit -m "Update CV and homepage"
git push origin main
```

`inbox/` 내부 자료는 위 명령에도 무시됩니다. 첫 push 전 GitHub 인증과 본인의 Git 이름·이메일 설정이 필요할 수 있습니다. 기존 Pages 설정인 `main` / `/(root)`로 배포되며 별도의 저장소, 토큰 파일, 자동 커밋 워크플로는 필요하지 않습니다.

공개 배포 후에는 `python source/check_live.py`로 현재 사이트와 CV의 일치 여부를 확인할 수 있습니다. 선택적인 브라우저 검증은 Node.js 22 이상과 Chrome/Chromium을 준비하고 `node source/check_layout.mjs`를 실행합니다. 자동 탐지가 안 되면 `CHROME_PATH` 환경변수에 실행 파일 경로를 지정합니다.

## 공개 파일 범위

이 저장소에 커밋된 파일은 모두 공개됩니다. PDF/영상 외에 편집 데이터와 생성 코드도 공개 대상입니다. Pages는 현재 저장소 루트에서 서비스하므로 소스 파일도 URL로 접근 가능할 수 있습니다. 공개하지 않을 자료는 `inbox/` 안에 두고, 배포 ZIP은 빌더가 지정한 공개 파일만 포함합니다.

논문 원고는 현재 배포하지 않습니다. 논문의 최종 제목·저자·IEEE TNSRE 제출 상태(2026)와 연구 소개·그림·공개 영상을 유지합니다. 제출은 게재 승인이나 출판을 뜻하지 않습니다.
