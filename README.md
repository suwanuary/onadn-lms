# ONADN · LMS Website Design Collection

직업훈련기관(건축·인테리어 분야)용 홈페이지 디자인 템플릿 2종을 소개하는 **내부 검토용 쇼케이스**입니다.
링크 하나로 두 템플릿을 비교하고, 실제 홈페이지를 새 탭에서 직접 체험할 수 있습니다.

- `index.html` — 쇼케이스 페이지 (첫 화면)
- `theme-A-studio-final.html` — Template A · STUDIO (다크형)
- `theme-B-light-final.html` — Template B · LIGHT (화이트형)

> 기관명, 연락처, 교육성과, 수강후기, 교육과정 정보와 AI 생성 이미지는 모두 시연용 예시입니다.
> 상담 신청 폼은 화면만 있으며, 입력한 내용은 어디에도 전송·저장되지 않습니다.

---

## 1. 파일 구성

```text
LMS_Website_Showcase/
├── index.html                  쇼케이스 페이지
├── theme-A-studio-final.html   A 다크형 홈페이지
├── theme-B-light-final.html    B 화이트형 홈페이지
├── .nojekyll                   GitHub Pages 설정용 빈 파일 (지우지 마세요)
├── README.md                   이 문서
├── assets/
│   └── showcase/               쇼케이스에 쓰인 실제 화면 캡처
│       ├── preview-A.png, preview-B.png      템플릿 대표 화면
│       ├── color-blue/green/orange/purple.jpg 포인트 컬러 변경 화면
│       ├── course-*.jpg                       교육과정 레이아웃 3종
│       ├── sec-*.jpg                          섹션 예시 6종
│       ├── exp-*.jpg                          모션 소개 화면
│       └── mobile-*.png                       모바일 화면
└── 리소스모음/
    ├── images/   about, bim, cad, consult, design, facility, featured,
    │             interior, portfolio, practice, project, space, timber (.png)
    └── video/    hero_A.mp4, hero_B.mp4, hero_A_poster.jpg, hero_B_poster.jpg
```

`.nojekyll`은 맥/윈도우 탐색기에서 숨김 파일로 보일 수 있습니다. 업로드할 때 빠지지 않았는지 확인하세요.

## 2. 내 컴퓨터에서 미리 보기

**가장 간단한 방법:** `index.html`을 더블클릭해 크롬으로 엽니다.

브라우저에 따라 로컬 파일에서 영상 자동재생이 막힐 수 있습니다. 그럴 때는 간단한 로컬 서버로 엽니다.

- VS Code 사용 시: 확장 프로그램 **Live Server** 설치 → `index.html` 우클릭 → *Open with Live Server*
- 또는 터미널에서 이 폴더로 이동한 뒤 `python3 -m http.server 8000` 실행 → 브라우저에서 `http://localhost:8000` 접속

(로컬 주소는 미리 보기용입니다. 파일 안에는 로컬 주소가 들어 있지 않습니다.)

## 3. GitHub 저장소 만들기

1. [github.com](https://github.com) 로그인 → 오른쪽 위 **+** → **New repository**
2. Repository name 입력 (예: `lms-showcase`). 영문 소문자와 하이픈 권장
3. 공개 범위 선택 — **아래 7번 "공개 전 확인 사항"을 먼저 읽어 주세요.**
   (무료 계정에서 GitHub Pages는 Public 저장소에서만 쓸 수 있고, 배포된 주소는 누구나 열 수 있습니다.)
4. **Create repository** 클릭

## 4. 파일 올리기

1. 새 저장소 화면에서 **uploading an existing file** 링크(또는 **Add file → Upload files**) 클릭
2. `LMS_Website_Showcase` 폴더를 연 뒤, **폴더 안의 내용 전체**(index.html, assets, 리소스모음, .nojekyll 등)를 선택해 끌어다 놓습니다.
   - 폴더 자체를 올리면 주소가 한 단계 깊어지니, 반드시 **안의 내용**을 올려 주세요.
   - `index.html`이 저장소 첫 화면(최상위)에 보여야 합니다.
3. 업로드가 끝나면 아래 **Commit changes** 클릭

참고: 웹 업로드는 파일 하나당 25MiB까지 가능합니다. 이 프로젝트에서 가장 큰 파일은 영상(각 약 13MB)이라 문제없습니다. 한 번에 올리는 파일이 많아 실패하면 `리소스모음` 폴더를 따로 나눠 올리세요.

## 5. Settings → Pages 설정

1. 저장소 상단 **Settings** → 왼쪽 메뉴 **Pages**
2. **Build and deployment** 항목에서
   - Source: **Deploy from a branch**
   - Branch: **main** / 폴더: **/ (root)**
3. **Save** 클릭

## 6. 배포 주소 확인

- 저장 후 1~3분 뒤 같은 Pages 화면 위쪽에 주소가 표시됩니다.
  형식: `https://계정이름.github.io/저장소이름/`
- 저장소 **Actions** 탭에서 초록색 체크가 뜨면 배포 완료입니다.
- 이 주소 하나로 쇼케이스와 두 홈페이지를 모두 확인할 수 있습니다.
- 수정 사항을 다시 올리면 몇 분 뒤 자동으로 반영됩니다. 바로 안 바뀌면 새로고침(Ctrl+Shift+R / Cmd+Shift+R)을 해 보세요.

## 7. 이미지·영상 교체 방법

파일 이름과 위치를 **그대로 유지**한 채 같은 이름의 파일로 덮어쓰면 됩니다. HTML은 수정할 필요가 없습니다.

| 바꾸려는 것 | 파일 위치 | 주의 |
|---|---|---|
| 홈페이지 사진 | `리소스모음/images/*.png` | 이름·확장자(.png) 그대로, 소문자 유지 |
| 메인 영상 | `리소스모음/video/hero_A.mp4`, `hero_B.mp4` | 25MiB 이하 권장 (넘으면 웹 업로드 불가) |
| 영상 첫 화면(포스터) | `리소스모음/video/hero_A_poster.jpg`, `hero_B_poster.jpg` | 새 영상의 첫 장면으로 함께 교체 |
| 쇼케이스 대표 화면 | `assets/showcase/preview-A.png`, `preview-B.png` | 홈페이지 디자인이 바뀌면 다시 캡처 |

- GitHub는 **대소문자를 구분**합니다. `Hero_A.mp4`와 `hero_A.mp4`는 다른 파일입니다.
- 확장자를 바꾸면(예: .png → .webp) 화면에 이미지가 나오지 않습니다.
- 교체 방법: 저장소에서 해당 폴더로 이동 → **Add file → Upload files** → 같은 이름 파일을 올리고 Commit

## 8. 외부 공개 전 확인 사항

GitHub Pages 주소는 **링크를 아는 누구나 열 수 있습니다.** "내부 검토용" 문구만으로 접근이 막히지 않습니다. 실제 공개는 회사 승인 후 진행해 주세요.

- [ ] 회사 공개 승인을 받았는지
- [ ] 화면의 기관명·연락처(02-1234-5678 등)·사업자번호가 모두 가상의 예시인지
- [ ] 취업률·수료생 수·합격률·만족도·수강후기가 실제 성과처럼 보이지 않는지 (쇼케이스 하단 안내 문구 유지)
- [ ] AI 생성 이미지가 실제 시설·수강생·작품으로 오해되지 않는지
- [ ] 상담 폼, 로그인·회원가입 버튼이 실제로 작동하는 기능처럼 안내되지 않았는지
- [ ] 전화·카카오톡 버튼이 실제 연락처에 연결되어 있지 않은지 (현재 연결 없음)
- [ ] 개인정보, 비밀번호, API 키, 내부 문서, 다른 프로젝트 파일이 폴더에 섞여 있지 않은지
- [ ] 배포 주소에서 쇼케이스 → LIVE PREVIEW 버튼 → 두 홈페이지가 모두 열리는지
- [ ] 휴대폰에서 직접 열어 메뉴·하단 상담 버튼·영상이 정상인지

검색 노출을 줄이기 위해 `index.html`에 검색 제외 태그(noindex)를 넣어 두었지만, 접근 자체를 막지는 못합니다.
