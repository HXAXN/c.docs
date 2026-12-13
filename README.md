# ★C:\내 문서 포트폴리오★

연두색 노트북 화면에서 폴더를 열고, 파일을 누르면 XP 브라우저 모양의 블로그 창으로 포트폴리오를 보여 주는 메인 페이지입니다. 빌드 과정 없이 이 폴더를 그대로 올리면 동작합니다.

## 구성

```
index.html                   페이지, 스타일, 스크립트, 프로젝트 데이터 전부
favicon.png                  탭 아이콘
apple-touch-icon.png         아이폰 홈 화면 아이콘
assets/frame.webp            노트북 본체 (배경·화면 자리 투명)
assets/screen_bg.webp        노트북 화면 배경
assets/stickers/             본체 스티커 5개
assets/icons/                픽셀 아이콘 SVG (페이지는 index.html 안의 같은 그림을 씀, 따로 쓰고 싶을 때용)
assets/DOSSaemmul-main.woff2 도스샘물 (페이지에 쓰인 글자만 남긴 서브셋)
licenses/                    폰트 라이선스
```

갈무리11 폰트는 jsDelivr CDN에서 불러옵니다.

## GitHub Pages로 올리기

1. 새 저장소를 만들고 이 폴더 안의 파일을 저장소 맨 위에 올립니다. index.html이 저장소 최상단에 있어야 합니다.
2. Settings → Pages에서 Source를 Deploy from a branch, 브랜치를 main, 폴더를 / (root)로 정하고 저장합니다.
3. 몇 분 뒤 `https://<아이디>.github.io/<저장소이름>/` 에서 열립니다.

저장소 이름을 `<아이디>.github.io`로 만들면 주소가 `https://<아이디>.github.io/` 가 됩니다. 메인 페이지는 이쪽이 깔끔합니다.

## 내용 바꾸기

- 프로젝트 목록은 index.html 스크립트의 `CATS`에 있습니다. 지금은 전부 샘플입니다.
- 편지 아이콘이 여는 주소는 `LINK`에 있습니다.
- 글을 바꾸면 새로 쓰인 글자가 도스샘물 서브셋에 없을 수 있어서, 그 글자는 갈무리로 보입니다. 이때는 원본 도스샘물로 서브셋을 다시 만들어야 합니다.

## 폰트 출처

- 글꼴(폰트)로 도스샘물체(leedheo 제작)를 사용하였습니다. 원출처: https://github.com/hurss/fonts (MIT). 웹용으로 글자를 줄인 서브셋이며, 내부 폰트 이름은 InsoSaemmulSub로 바꿨습니다.
- 갈무리11, Lee Minseo. https://github.com/quiple/galmuri (SIL OFL 1.1, CDN 로드)
