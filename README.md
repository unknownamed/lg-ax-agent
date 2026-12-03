# LG AX · 상품기획 에이전트 배포본

주방 가전의 후기와 공식 제품 자료를 비교하고 개선안을 보고서로 읽는 상품기획 도구의 배포 저장소입니다. 기획자는 팀이 배포한 ZIP을 풀고, 쓰는 실행기에 맞는 작업 폴더를 연 뒤 제품과 질문을 지정합니다.

결과물은 기획 제안을 먼저 보여 주는 웹 화면과 원문을 대조할 수 있는 근거 부록입니다. 개발용 저장소에서 생성한 합성 자료 화면으로 결과물의 형태를 미리 볼 수 있습니다.

![합성 시험 자료로 만든 상품 기획안과 근거가 결과 뷰어에 표시되는 과정](https://raw.githubusercontent.com/unknownamed/lg-ax-harness/37367cbcb7f7653b5f791a2d7ba3df6fc4e5327f/docs/demo/walkthrough.gif)

## 팀 배포본 사용하기

1. [팀의 v0.20.0 시험판](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-agent/releases/tag/product-v0.20.0)에서 `lg-ax-judge-product-v0.20.0.zip`을 받습니다.
2. 새 폴더에 압축을 풀고 ZIP 최상위의 **README.md**를 엽니다. 사용 중인 Codex 또는 Claude Code에 맞춰 시작 파일과 준비물을 확인합니다.
3. 기획 결과는 브라우저에서 먼저 읽고, 원문과 상세 비교가 필요할 때 근거 부록을 엽니다. 결과 웹을 옮길 때는 `index.html`과 `view-data.js`를 함께 보관합니다.

[사용 안내를 AI와 읽는 방법](agent.md) · [황대겸의 기획 코어 구현 PR](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-2026/pull/251)

## ZIP에서 무엇을 확인하나요?

팀의 `product-v0.20.0` 심사용 ZIP에는 최상위 `README.md`와 `bundle-manifest.json`, 실행기별 작업 폴더가 들어 있습니다. 배포된 ZIP을 내려받아 공개 `SHA256SUMS.txt`와 일치하는지 확인했습니다. 모델이 응답하는 전체 흐름을 사용하려면 해당 실행기 계정이 필요합니다. 황대겸의 작업은 [상품기획 코어](https://github.com/unknownamed/lg-ax-2026)와 [결과 뷰어](https://github.com/unknownamed/lg-ax-harness)에서 확인할 수 있습니다.

[팀 원본 저장소](https://github.com/2026-LG-kitchen-chicken-team/lg-ax-agent) · [기존 팀 README](https://github.com/unknownamed/lg-ax-agent/blob/4242d94bcb4cb3563b92a417a6d5b4d2c363d418/README.md)
