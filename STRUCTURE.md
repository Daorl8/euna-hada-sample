# STRUCTURE · euna-hada-sample (v0.1 · 원페이지 · Q&A Notebook)

```
euna-hada-sample/
├─ index.html                   단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml                name = euna-hada-sample → euna-hada-sample.lgt3232.workers.dev
├─ .assetsignore                img/ · _old/ · 문서 · _deploy 배포 제외
├─ eh-outfit-v01.woff2          영문(Outfit 300–600 · 라틴만)
├─ eh-pretendard-v01.woff2      본문 · 한글(Pretendard 300–800)
├─ eh-hero.webp                 손목 클리어 왁스(#11 아래쪽 · 4:5)
├─ eh-leg.webp                  다리 왁싱(#45 아래쪽 · 4:5)
├─ og-eh.jpg · favicon.png
├─ img/                         원본 51장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더(+ `.snav`) → 히어로(피치 · h1 + 슬로건 + 버튼 + 노트 액자 사진) → `#about` → `#qna`(피치 띠 · 노트 카드 4) → `#menu`(얼굴 · 눈썹 / 임산부 · 발 / 바디) → `#visit`(피치 띠 · 정보 + 지도) → 마무리 문장 + 버튼 → 푸터 + `.quick`(네이버 예약 · 톡톡 · 길찾기).

## 규칙
- 색: 흰 · 피치 #FFF1E2 · 먹 #2A2623 · 보조 #625953 · 선 #EADFD3 · 주황 #E8701E(형광펜 `.mk` · 번호 바탕 · 스프링 선 · 글자색 X).
- 노트: `.book`(1.5px 먹선 + 6px 그림자) · `::before` 스프링(radial + repeating 그라디언트 · 장식) · 히어로 사진 · Q&A 카드.
- 히어로 슬로건 클래스는 `.slogan`(`.line`은 버튼 클래스와 겹쳐서 씀 금지).
- 템플릿 기본 `figure{margin:0}`(R-84) · 인쇄 리빌 `transition:none`(R-85) · `p:not([class])`(R-62/64) · 헤더 불투명(R-61) · 앵커 112/78(R-60) · `.snav`(R-59) · `is-in`(R-57) · R-25 앵커(R-68) · 899.98(R-70) · 네이버 예약 = booking.naver(R-77 · R-79) · @핸들 nw(R-82) · 모서리 2px.
- 나타나기: 902디자인 방식 · 리빌 안 absolute는 `.book::before` 스프링(`.book`이 relative라 기준 그대로).

## 링크
- 네이버 예약 booking.naver.com/booking/13/bizes/478496/items/3809628(메인) · 톡톡 talk.naver.com/ct/w47w5a · 카카오 예약 pf.kakao.com/_GsxblK · 전화 0507-1363-7924 · 네이버 지도 place 1751316090 · 블로그 uouzzeun · 인스타 @euna_hada_official · 유튜브 @은아하다
