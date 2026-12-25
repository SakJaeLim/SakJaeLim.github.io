# goose 링크 허브 — sakjaelim.github.io/goose-hub

`@goose.30755188` 브랜드용 링크 허브 정적 페이지입니다.
LittleLink(https://github.com/sethcottle/littlelink, MIT, Seth Cottle) 기반에 goose 테마를 얹었습니다.
빌드 도구 없음 — 파일만 그대로 올리면 GitHub Pages에서 열립니다.

## 폴더 구성

| 경로 | 내용 |
|---|---|
| `index.html` | 프로필(아바타·이름·한 줄 소개), 활성 버튼 4개, "곧 추가됩니다"(1편·3편·4편), 푸터 |
| `css/reset.css`, `css/style.css` | LittleLink 기본 스타일 (MIT) |
| `css/goose.css` | goose 테마 — 세이지 `#6F8F6B` · 크림 `#FBF1DC` · 먹 `#1F3A34` |
| `images/goose-avatar.jpg` / `@2x.jpg` | 프로필 아바타 (512 / 1024) |
| `images/favicon.png`, `images/apple-touch-icon.png` | 파비콘 64, 홈화면 아이콘 180 |
| `images/og-image.png` | 공유 미리보기 1200×630 |
| `fonts/*.woff2` | Open Sans 4종 (로컬) |
| `LICENSE.md` | LittleLink MIT 고지 |
| `.nojekyll` | GitHub Pages가 Jekyll 빌드를 건너뛰게 함 |

## 로컬 미리보기

```bash
python3 -m http.server 8765 --directory downloads/goose_hub_site
# 브라우저에서 http://localhost:8765
```

## 배포 (완료 — 2026-12-25)

- 위치: `SakJaeLim/SakJaeLim.github.io` 저장소의 `goose-hub/` 폴더 (GitHub Pages는 이미 켜져 있음)
- 공개 주소: https://sakjaelim.github.io/goose-hub/
- 수정 후에는 `goose-hub/` 폴더를 커밋·push만 하면 1~2분 안에 반영됩니다.

```bash
git add -A && git commit -m "update" && git push
```

> 주소가 바뀌면 `index.html`의 `canonical`·`og:url`·`og:image`·`twitter:image` 안의
> `sakjaelim.github.io/goose-hub`도 같이 바꿔 주세요.

## "곧 공개" 도구 3개 켜는 법 (10초)

`index.html`에서 `곧 공개` 주석 블록을 풀고 `href`만 바꿉니다.

| 도구 | href 자리 |
|---|---|
| 1편 언제 만날까? | `PUT-EP1-PUBLIC-URL` |
| 3편 겨울 얼음낚시 달력 | `PUT-EP3-PUBLIC-URL` |
| 4편 우선순위 보드 | `PUT-EP4-PUBLIC-URL` |

그리고 바로 아래 있는 "곧 추가됩니다" 목록에서 해당 줄을 지웁니다.
세 개 모두 켜지면 `<section class="coming-soon">` 블록도 통째로 지우면 됩니다.

## 버튼 목록 (활성)

1. 🏠 집쥽쥽 — 매물·공공임대·청약 지도 → 집쥽쥽 공개 링크
2. 인스타그램 `@goose.30755188` → https://www.instagram.com/goose.30755188/
3. 스레드 `@goose.30755188` → https://www.threads.net/@goose.30755188
4. 맞춤 생활 도구 제작 문의 (DM) → https://www.instagram.com/goose.30755188/
