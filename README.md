# Pan Docs 한국어판

게임보이 기술 문서 [Pan Docs](https://gbdev.io/pandocs/)의 비공식 한국어 번역입니다.

**읽기: https://ikheejo.github.io/pandocs-ko/**

- 원문: [gbdev/pandocs](https://github.com/gbdev/pandocs) (번역 기준 커밋: [`728441a`](https://github.com/gbdev/pandocs/tree/728441ad545534989550d3f6c39782af43800b3b), 2026-12-13)
- AI(Claude)를 이용해 번역했습니다. 오역이 있을 수 있으니 중요한 내용은 원문과 함께 확인하세요.
- 페이지 주소와 앵커는 원문과 같습니다. 원문 링크에서 `gbdev.io/pandocs/`를 `ikheejo.github.io/pandocs-ko/`로 바꾸면 같은 위치의 한국어 설명이 열립니다.

## 번역 원칙

- 레지스터 이름(`LCDC`, `SCY` 등), 주소, 코드, 게임 제목, 회사 이름은 원문 그대로 둡니다.
- 제목 끝의 `{#...}`는 원문과 같은 앵커를 유지하기 위한 것이므로 바꾸지 마세요. 문서 안의 링크도 이 앵커를 가리킵니다.

## 고치기

`src/` 폴더의 마크다운 파일을 수정해 `main` 브랜치에 올리면 GitHub Actions가 사이트를 다시 만들어 배포합니다.

내 컴퓨터에서 빌드하려면 최신 안정판 Rust, Python 3, [mdBook](https://rust-lang.github.io/mdBook/) 0.5.4가 필요합니다.

```bash
pip install -r requirements.txt
mdbook build   # 결과물: docs/pandocs/
```

## 라이선스

원문과 마찬가지로 [CC0 1.0](LICENSE)(퍼블릭 도메인)으로 공개합니다.
