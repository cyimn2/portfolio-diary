# E쁘니 일기장 앱프로젝트 — Portfolio

Figma 디자인(port_최영일 / diary, node 2189:49891)을 HTML/CSS/JS로 퍼블리싱한 포트폴리오 페이지입니다.

- **1920 고정 스테이지**: 1920 모니터에서 1:1, 더 넓은 화면은 가운데 정렬(확대 없음), 1920 미만은 비율 그대로 축소
- **모바일 화면 10종**: Figma 4x 원본을 폰 테두리 기준으로 크롭해 1x·2x로 리샘플링, 그림자는 CSS drop-shadow
- **모션**: 우아한형제들 퍼블리싱과 동일 — 히어로 이미지 scale-in, 요소별 scroll reveal(아래 60px → 제자리 페이드)
- 호버 효과 없음, `prefers-reduced-motion` 대응

## 실행

```
python -m http.server 8000
```
