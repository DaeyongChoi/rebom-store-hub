# 리봄 AI 스토어 허브 (Rebom AI Store Hub)

리봄AI마케팅연구소의 소상공인 맞춤형 AI 매장 웹앱을 업종별로 통합 관리하는 1단계 허브입니다.

- **핵심 철학**: "내 상황에 맞게, 내가 주인이 되어 쓰는 AI" — 사장님 본인 계정의 무료 호스팅(GitHub Pages)에 매장별 저장소를 구축해 월 구독료 없이 소유하게 합니다.
- **설계 원칙**: 공통 업종 템플릿과 가게별 설정 파일(`store.config.json`)을 분리합니다.
- **주요 기능**:
  1. 업종·매장 현황판 (상태 필터 · 카드 편집 · 삭제 · `localStorage` 저장)
  2. 새 매장 `store.config.json` 생성기 (광명·서울 등 지역번호 불일치 사전 경고 포함)
  3. 영업용 데모 갤러리 (1호 카페마주 라이브 바로가기)
  4. 납품 4단계 표준 체크리스트 (진단 → 제작 → 이전·교육 → 사후 케어)
- **라이브 주소**: `https://daeyongchoi.github.io/rebom-store-hub/`

## 1호 데모 레퍼런스
- `templates/cafe-maju.config.json` — 카페마주 데모 1호 (`https://daeyongchoi.github.io/cafe-maju-demo/`)
- `store.schema.json` — 매장 설정 JSON 스키마 v1.0
