# LG AX · 상품기획 에이전트 배포본

LG전자와 함께하는 국립창원대 AX 해커톤에서 만든 주방 가전 상품기획 에이전트를 심사위원에게 나눠 준 배포 저장소입니다. 개발 저장소를 받지 않고도 Codex나 Claude Code에서 에이전트를 열 수 있도록, 실행기별 작업 폴더를 묶은 ZIP 시험판과 설치 스크립트를 담았습니다.

<img src="https://raw.githubusercontent.com/unknownamed/lg-ax-harness/37367cbcb7f7653b5f791a2d7ba3df6fc4e5327f/docs/demo/walkthrough.gif" width="700" alt="합성 시험 자료로 만든 기획 제안과 근거, 보고서가 결과 화면에 표시되는 모습">

에이전트를 한 번 실행하면 위와 같은 결과 화면과 보고서가 생깁니다. 시연 화면은 합성 시험 자료로 만들었습니다.

`Python` · `PowerShell` · `Bash` · `Codex` · `Claude Code`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026년 10월 16일 ~ 10월 18일 (커밋 기준) |
| 형태 | 해커톤 팀 프로젝트 4명 (팀 키친에서치킨먹기) |

## 주요 기능

| 구성 | 하는 일 |
| --- | --- |
| 심사용 ZIP | Codex·Claude Code 작업 폴더, 실행기별 시작 파일(`start_codex_gui` 등), 사용설명서를 한 파일로 묶었습니다. |
| `SHA256SUMS.txt` · `bundle-manifest.json` | 내려받은 ZIP이 배포한 파일과 같은지, 어떤 파일이 들어 있어야 하는지 확인합니다. |
| `install.py` | 지정한 릴리스 ZIP을 받아 체크섬과 매니페스트를 검사한 뒤 새 폴더에 풉니다. 기존 폴더는 덮어쓰지 않습니다. |
| `install.ps1` · `install.sh` | Windows와 macOS·Linux에서 `install.py`를 내려받아 해시를 확인하고 실행합니다. |
| `agent.md` | AI가 사용설명서를 도와 읽을 때 지킬 범위입니다. |

팀은 10월 17일부터 한 줄 설치 안내를 멈추고 ZIP을 직접 내려받는 방법을 기본으로 안내했습니다. 설치 스크립트는 기록용으로 남아 있습니다.

## 사용 방법

1. [product-v0.20.0 릴리스](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-agent/releases/tag/product-v0.20.0)에서 `lg-ax-judge-product-v0.20.0.zip`(약 25MB)과 `SHA256SUMS.txt`를 받습니다.
2. 두 값이 같은지 확인합니다.

   ```sh
   sha256sum lg-ax-judge-product-v0.20.0.zip
   # 81f6b50c8b65c03e585c86b014b2394d3e2d927911b15ec70c2ca71118822e79
   ```

3. 새 폴더에 압축을 풀고 맨 바깥의 `README.md` 사용설명서를 엽니다. 쓰는 실행기에 맞는 시작 파일을 실행합니다.

Codex 또는 Claude Code 계정과 uv·Python 3.12가 필요합니다. uv가 없으면 시작 파일이 설치 여부를 묻습니다. 위 체크섬은 2026년 12월에 릴리스 파일을 직접 내려받아 대조했습니다.

## 구조

```text
.
├── README.md
├── agent.md      AI 보조 안내 범위
├── install.py    릴리스 ZIP 설치기 (Python 3.12 이상)
├── install.ps1   Windows용 시작 스크립트
└── install.sh    macOS·Linux용 시작 스크립트
```

릴리스 ZIP 안에는 `codex/`·`claude/` 작업 폴더, 실행기별 시작 파일 8개, `judge.py`, `bundle-manifest.json`, 사용설명서가 들어 있습니다.

## 참고

- 팀 원본 저장소: [2026-LG-kitchen-chicken-team/lg-ax-agent](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-agent)
- 해커톤 프로젝트: [unknownamed/lg-ax-2026](https://github.com/unknownamed/lg-ax-2026) (제가 맡은 상품기획 판단 코어)
- 개발 저장소: [unknownamed/lg-ax-harness](https://github.com/unknownamed/lg-ax-harness) (제가 맡은 결과 보고서 출력)
- 기존 팀 README: [보기](https://github.com/unknownamed/lg-ax-agent/blob/4242d94bcb4cb3563b92a417a6d5b4d2c363d418/README.md)
