# Safeguardi — SaaS 랜딩페이지 퍼블리싱

Figma Community 공개 시안을 HTML / CSS / 바닐라 JS로 구현한 **시안 기반 퍼블리싱 샘플**입니다.
실제 의뢰 작업이 아니라, 공개 시안으로 연습한 포트폴리오용 작업입니다.
데스크톱·모바일 시안을 기준으로 태블릿 등 중간 화면까지 반응형으로 구현하고,
라이트/다크 테마와 웹 접근성(키보드 조작, 명도 대비 AA, 시맨틱 마크업)을 함께 다뤘습니다.

**🔗 사이트 보기: https://dahye831.github.io/Safeguardi/**

> 8개 섹션의 마크업, 스타일(반응형, 라이트/다크), 이미지·아이콘 에셋, 한글 문구까지 완성했습니다.

## 스크린샷

첫 화면 기준입니다. 테마는 기기(OS)의 라이트·다크 설정을 따릅니다.

| 데스크톱 라이트 (1440px)                                             | 데스크톱 다크 (1440px)                                            |
| -------------------------------------------------------------------- | ----------------------------------------------------------------- |
| ![데스크톱 라이트 테마 첫 화면](docs/screenshots/desktop-light.webp) | ![데스크톱 다크 테마 첫 화면](docs/screenshots/desktop-dark.webp) |

<p>
  <img src="docs/screenshots/mobile-light.webp" alt="모바일 라이트 테마 첫 화면 (393px)" width="300" />
  <img src="docs/screenshots/mobile-dark.webp" alt="모바일 다크 테마 첫 화면 (393px)" width="300" />
</p>

## 디자인 출처

- 시안: [UI/UX Project - SafeguardI SAAS Landing Page Design](https://www.figma.com/community/file/1435911763615945194/ui-ux-project-safeguardi-saas-landing-page-design) (Figma Community)
- 디자이너: [Lamfigo (@lamfigo)](https://www.figma.com/@lamfigo)
- 이 저장소는 퍼블리싱(코드 구현) 연습·포트폴리오 목적이며, 디자인의 저작권은 원작자에게 있습니다.
  시안의 라이선스에 따라 디자인 재판매나 유료 디지털 상품 제작에는 사용하지 않습니다.

## 구현 범위

| 섹션           | 내용                                                                     |
| -------------- | ------------------------------------------------------------------------ |
| 상단 배너      | 공지 띠, 닫기 버튼                                                       |
| 헤더           | 로고, 주 메뉴, CTA, 모바일 햄버거 메뉴 (시안에 없는 열린 화면 직접 설계) |
| 히어로         | 배지, 제목, CTA, 배경 장식, 떠 있는 로고 카드, 대시보드 이미지           |
| 기능 소개 ×2   | Why Us, Features — 설명 + 체크 목록 + 그림 (라이트·다크 따로)            |
| 신뢰 기업 로고 | 12개 로고 격자 (모바일 2열 / 태블릿 4열 / 데스크톱 6열)                  |
| 요금제 비교표  | 768px 이상 시맨틱 `<table>`, 767px 이하 플랜별 카드 목록                 |
| 푸터           | 회사 정보, 바닥글 메뉴, 저작권·약관 링크, 소셜 링크                      |

## 기술 스택

- HTML5, CSS3(커스텀 프로퍼티, Cascade Layers), Vanilla JS(ES Modules)
- Vite — 개발 서버와 정적 빌드
- Prettier — 코드 포맷
- 폰트: 본문 Inter, 제목 SF Pro Display(설치된 기기에서만), 한글 Pretendard
- GitHub Actions + GitHub Pages — `main`에 푸시하면 자동 빌드·배포 (`.github/workflows/deploy.yml`)

## 실행 방법

Node.js 20 이상이 필요합니다.

```bash
npm install      # 의존성 설치
npm run dev      # 개발 서버 (http://localhost:5173)
npm run build    # dist/ 에 정적 파일 생성
npm run preview  # 빌드 결과 미리보기
npm run format   # Prettier로 코드 정리
```

## 폴더 구조

```
index.html
src/
  main.js            스크립트 진입점
  scripts/           기능별 JS
  styles/
    main.css         @layer 순서 + @import
    reset.css        브라우저 기본값 초기화
    tokens.css       디자인 토큰 (라이트/다크)
    base.css         태그 기본 스타일
    layout/          배치 (container 등)
    components/      BEM 블록별 스타일
    utilities.css    sr-only, skip-link
  assets/icons/      아이콘 SVG
public/              이미지, 폰트
docs/                시안에서 추출한 토큰·섹션 스펙 기록
```

## 구현 원칙

- **반응형**: 모바일 우선. 시안 그리드 가이드에 맞춰 Mobile(~767px, 4컬럼) / Tablet(768~1023px, 6컬럼) / Desktop(1024px~, 12컬럼). 태블릿 시안이 없어 섹션별로 데스크톱·모바일 디자인 중 맞는 쪽을 골라 적용 (docs/responsive.md)
- **테마**: OS 설정(`prefers-color-scheme`)을 따르고, `data-theme`으로 직접 전환 가능
- **CSS 구조**: 디자인 토큰(커스텀 프로퍼티) + BEM 클래스 + `@layer`로 우선순위 관리
- **접근성**: 시맨틱 랜드마크, 제목 순서, 본문 바로가기, `:focus-visible`, 명도 대비 AA
- **한글 대응**: `word-break: keep-all`, 제목 `text-wrap: balance`(줄 길이 고르게), 읽기 편한 줄 간격
- **이미지**: WebP, `loading="lazy"`, 크기 속성으로 레이아웃 흔들림 방지, `srcset`으로 화면 크기에 맞는 그림, 테마별 그림은 지금 테마 것만 표시

## 작업하며 결정한 것

- **시안에 없는 화면은 디자인 시스템 안에서 보완**: 모바일 메뉴 열린 화면, 태블릿 화면 (docs/sections/mobile-menu.md, docs/responsive.md)
- **요금제는 표와 카드를 따로 마크업**: 좁은 화면에서 표를 억지로 줄이지 않고, 스크린 리더도 각 칸을 "포함/미포함"으로 읽도록 했습니다.
- **시안끼리 값이 다른 곳은 기록하고 하나로 맞춤**: 라이트/다크·데스크톱/모바일 프레임 사이의 차이와 선택 이유를 docs/sections/에 남겼습니다.
- **문구는 한글로 옮김**: 시안의 영문 문구를 한국어 사용자에게 맞게 옮겼습니다. 브랜드·회사 이름, 미국 주소, 시안 이미지(대시보드·차트) 속 글자는 원본 그대로 두었습니다.
- **명도 대비 예외도 기록**: AA 기준에 못 미치는 시안 색 2곳은 시안을 따르되, 대비 값과 대안 색을 함께 적었습니다 (docs/sections/pricing.md, docs/sections/footer.md).
