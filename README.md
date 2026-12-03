# LG AX · 상품기획 에이전트 배포본

주방 가전의 후기와 공식 제품 자료를 비교하고 개선안을 보고서로 읽는 상품기획 도구의 배포 저장소입니다. 기획자는 팀이 배포한 ZIP을 풀고, 쓰는 실행기에 맞는 작업 폴더를 연 뒤 제품과 질문을 지정합니다.

결과물은 기획 제안을 먼저 보여 주는 웹 화면과 원문을 대조할 수 있는 근거 부록입니다. 개발용 저장소에서 생성한 합성 자료 화면으로 결과물의 형태를 미리 볼 수 있습니다.

![합성 시험 자료로 만든 상품 기획안과 근거가 결과 뷰어에 표시되는 과정](https://raw.githubusercontent.com/unknownamed/lg-ax-harness/37367cbcb7f7653b5f791a2d7ba3df6fc4e5327f/docs/demo/walkthrough.gif)

## 상품기획 프로젝트에서 이 배포본의 역할

팀의 [웹 작업실](https://github.com/unknownamed/lg-ax-2026)은 후기와 제품 자료를 읽고 기획 질문을 구성하는 과정을 보여 줍니다. 이 저장소에서는 같은 프로젝트의 시험판을 내려받아 실행기에 맞는 환경에서 열 수 있습니다. [결과 뷰어](https://github.com/unknownamed/lg-ax-harness)에서는 완성된 개선안과 근거 부록을 읽을 수 있습니다.

검수에서는 배포 ZIP의 내용과 체크섬을 확인하고, 합성 기획 결과를 내보내 브라우저에서 열었습니다. 외부 모델을 호출해 새 상품기획안을 만드는 단계는 별도입니다.

## 팀 배포본 사용하기

1. [팀의 v0.20.0 시험판](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-agent/releases/tag/product-v0.20.0)에서 `lg-ax-judge-product-v0.20.0.zip`을 받습니다.
2. 새 폴더에 압축을 풀고 ZIP 최상위의 **README.md**를 엽니다. 사용 중인 Codex 또는 Claude Code에 맞춰 시작 파일과 준비물을 확인합니다.
3. 기획 결과는 브라우저에서 먼저 읽고, 원문과 상세 비교가 필요할 때 근거 부록을 엽니다. 결과 웹을 옮길 때는 `index.html`과 `view-data.js`를 함께 보관합니다.

[사용 안내를 AI와 읽는 방법](agent.md) · [황대겸의 기획 코어 구현 PR](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/251)

## 내려받은 배포본과 생성 결과를 어떻게 구별하나요?

심사자가 처음 받는 것은 실행에 필요한 작업 폴더가 담긴 ZIP입니다. 제품과 질문을 골라 한 차례 실행하고 나면, 기획 제안과 그 근거를 읽을 결과물이 따로 생깁니다. 배포본의 파일 검증과 기획 결과의 내용 검토는 각각 다른 시점에 합니다.

| 확인 시점 | 열어 볼 자료 | 판단할 수 있는 것 |
| --- | --- | --- |
| ZIP을 받았을 때 | 릴리스의 `SHA256SUMS.txt` | 내려받은 바이트가 팀에서 배포한 버전과 일치하는지 |
| 실행기를 선택할 때 | ZIP 최상위 README와 `bundle-manifest.json` | 어떤 묶음을 받았고 어느 작업 폴더에서 시작해야 하는지 |
| 결과를 전달받았을 때 | 결과 웹과 근거 부록 | 제안이 인용한 후기와 기존 제품 설명이 실제로 그 제안을 뒷받침하는지 |

위 시연은 개발 하네스가 합성 자료로 만든 **세 번째 단계**입니다. 패키지 해시는 전송·버전 확인에 사용하며, 내용의 타당성은 마지막 단계에서 원문을 대조해 판단합니다. [팀 릴리스](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-agent/releases/tag/product-v0.20.0) · [결과 뷰어 구현](https://github.com/unknownamed/lg-ax-harness)

## ZIP에서 무엇을 확인하나요?

팀의 `product-v0.20.0` 심사용 ZIP에는 최상위 `README.md`와 `bundle-manifest.json`, 실행기별 작업 폴더가 들어 있습니다. 배포된 ZIP을 내려받아 공개 `SHA256SUMS.txt`와 일치하는지 확인했습니다. 모델이 응답하는 전체 흐름을 사용하려면 해당 실행기 계정이 필요합니다. 황대겸의 작업은 [상품기획 코어](https://github.com/unknownamed/lg-ax-2026)와 [결과 뷰어](https://github.com/unknownamed/lg-ax-harness)에서 확인할 수 있습니다.

[팀 원본 저장소](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-agent) · [기존 팀 README](https://github.com/unknownamed/lg-ax-agent/blob/4242d94bcb4cb3563b92a417a6d5b4d2c363d418/README.md)
