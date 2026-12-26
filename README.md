# yuik

미니앱과 HTML 결과물을 모아 배포·공유하는 저장소입니다. (`main` 브랜치 푸시 시 Cloudflare Pages 자동 배포)

## 현재 항목

- **상주 루프 · AI 관광 패스**
  - 공식 라이브 주소: https://sangju-loop-tour.awakepansy4.chatgpt.site/#home
  - 피클 백업본: `./sangju-loop/`

## Cloudflare Pages 연동

1. Cloudflare Dashboard → **Workers 및 Pages** → **애플리케이션 생성** → **Git 리포지토리에서**
2. GitHub 저장소 `kyi1996-pixel/yuik` 선택
3. 프로덕션 브랜치 `main`, 빌드 명령어 없음(정적 파일), 출력 디렉터리 `/`
