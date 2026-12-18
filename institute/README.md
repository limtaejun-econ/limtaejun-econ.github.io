# 가계·거시 연구소 (Household Macroeconomics Institute)

임태준 동국대학교 경제학과 교수가 설립한 경제 연구 미디어의 시범 공개 페이지입니다.
동국대학교가 운영하거나 보증하는 기관이 아닙니다.

- 공개 주소: https://limtaejun-econ.github.io/institute/
- 저장소: `limtaejun-econ/limtaejun-econ.github.io` 안의 `institute/` 폴더
- 상태: 시범 공개(검색엔진 노출 막음, 구독 폼은 아직 연결 안 됨)

---

## 폴더 구조

```
institute/
├── index.html                  페이지 전체 (HTML, CSS, JS가 한 파일에 들어 있음)
├── README.md                   이 문서
└── assets/
    ├── img/
    │   ├── founder.jpg         설립자 사진 (소개 섹션)
    │   ├── og.png              링크 공유 미리보기 이미지 1200×630
    │   ├── fields/             분야 일러스트 (브리프 아카이브 분야 타일)
    │   │   ├── housing.jpg     주택
    │   │   ├── finance.jpg     금융
    │   │   ├── entre.jpg       창업
    │   │   ├── social.jpg      사회보험
    │   │   └── demo.jpg        인구 변화
    │   └── households/         첫 화면 막대 애니메이션의 가계 아이콘
    │       └── hh-01.webp … hh-12.webp
    └── brand/
        ├── logo.svg            로고 원본 (페이지에는 SVG로 직접 들어가 있음)
        ├── card/               카드뉴스 만들기 도구가 쓰는 배경
        │   ├── card-navy.jpg, card-paper.jpg
        │   └── brush-navy.png, brush-paper.png   (제목 밑줄용 붓 자국)
        └── video/              유튜브 썸네일·쇼츠 배경
            ├── yt-navy.jpg
            └── shorts-navy.jpg
```

새 이미지를 넣을 때는 종류별 폴더에 넣고 `index.html`에서 같은 경로(`assets/...`)로 부르면 됩니다.
카드뉴스 배경 경로는 `index.html` 아래쪽 스크립트 안에 글자로 들어 있으니, 파일 이름을 바꾸면 거기도 함께 바꿔야 합니다.

## 고치고 올리는 방법

1. `index.html`을 고칩니다. (내용은 섹션별로 `id="featured"`, `id="press"`, `id="policy"`, `id="share"`, `id="briefs"`, `id="researchers"`, `id="about"`, `id="more"` 순서로 들어 있습니다.)
2. 저장소의 `institute/` 폴더에 올립니다. GitHub 웹에서는 폴더를 열고 **Add file → Upload files**로 끌어다 놓은 뒤 Commit 하면 됩니다.
3. 1~2분 뒤 공개 주소에 반영됩니다. 바로 안 보이면 새로고침(Shift+새로고침)하세요.

## 정식 공개 전에 할 일

- [ ] **검색 노출:** `index.html` 맨 위의 `<meta name="robots" content="noindex, nofollow">` 줄을 지우면 검색엔진에 잡힙니다.
- [ ] **숫자 자리표시:** 브리프·정책 브리프 견본의 `○○` 자리는 발간 때 실제 모형 추정치로 채웁니다. 숫자는 모형 추정치이며 전망치가 아님을 계속 밝힙니다.
- [ ] **구독 폼:** 지금은 눌러도 "시안 화면이라 아직 구독이 등록되지 않습니다"만 뜨고 아무 데도 보내지 않습니다. 이메일 서비스(예: Stibee, Mailchimp, Buttondown, Substack 등)를 고른 뒤 그 서비스의 폼 주소로 연결합니다. 개인정보 수집·이용 동의 문구가 함께 필요합니다.
- [ ] **심사 중 논문:** 연구자 섹션과 카드에 워킹페이퍼와 공저자 이름이 보입니다. 공개 전에 공저자와 상의해 두는 것을 권합니다.
- [ ] **겸직·대외활동:** 유료 전환이나 외부 의뢰를 받기 전에 학교 겸직 허가 규정을 확인합니다.
- [ ] **재원·이해상충 공개:** 소개 섹션의 "확정되면 이 자리에 공개합니다" 부분을 채웁니다.

## 나중에 유료로 전환할 때

GitHub Pages는 정적 호스팅이라 결제나 회원 로그인을 직접 처리하지 못합니다. 선택지는 크게 세 가지입니다.

1. **뉴스레터 플랫폼으로 유료 구독:** 공개 페이지는 여기 두고, 유료 브리프는 Substack·스티비 같은 플랫폼의 유료 구독으로 운영합니다. 가장 간단합니다.
2. **멤버십 CMS로 이전:** Ghost 같은 멤버십 기능이 있는 사이트로 옮기고 이 페이지의 디자인을 테마로 씁니다.
3. **별도 도메인 + 결제 연동:** 연구소 도메인을 사고 Netlify/Vercel 등으로 옮겨 결제 서비스(토스페이먼츠, Stripe 등)를 붙입니다. 개발 작업이 가장 많습니다.

어느 쪽이든 이 폴더를 그대로 옮겨 쓸 수 있도록 이미지와 경로를 `assets/` 아래에 모아 두었습니다.
도메인을 옮기면 `index.html` 맨 위의 `og:url`, `og:image`, `canonical` 주소 세 곳을 새 주소로 바꿔야 합니다.

## 알아 둘 점

- 글꼴은 Google Fonts(Hahmlet, IBM Plex Sans KR, IBM Plex Mono)에서 불러옵니다.
- 정책 브리프 견본은 화면 높이에 맞춰 보이는 항목 수가 바뀌고, 나머지는 "펼치기"로 봅니다. 인쇄하면 모두 나옵니다.
- 페이지 안의 수치는 모두 자리표시이거나 모형 추정치입니다. 실측치나 전망치로 쓰지 않습니다.
