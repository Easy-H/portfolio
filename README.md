# EasyH 포트폴리오

게임 프로그래머 이지헌의 포트폴리오입니다. → <https://easy-h.github.io/portfolio/>

이 저장소에는 문서만 있습니다. `main`에 push하면 GitHub Actions가 [underpromotion](https://github.com/chess-freak/underpromotion) 빌더로 사이트를 만들어 배포합니다.

## 구조

```
configure.yaml        사이트 이름, 이메일, 색
page.yaml             첫 화면의 구역과 활동 목록. `대표` 태그가 붙은 글은 카드 목록에서 빠진다
docs/
├ 소개.md
├ 기술.md             첫 화면의 기술 스택 배지
├ 대표.md             첫 화면의 대표 프로젝트 배너. 세로용은 대표-세로.md
└ projects/
  ├ Cross-Number.md      글. 파일 이름이 주소가 된다
  └ Cross-Number.yaml    썸네일, 카드 문구, 버튼
img/, video/          글에서 쓰는 그림과 영상. 그림은 img/projects/글이름/에 모은다
themes/portfolio-overview.css  프로젝트 글의 Marp 테마
themes/portfolio.css  첫 화면 대표 배너의 Marp 테마
overview/             전체 요약 포트폴리오와 설계 문서. 사이트에는 나오지 않는다
```

## 프로젝트 추가하기

`docs/projects/`에 `글이름.md`와 `글이름.yaml`을 만듭니다. 글은 16:9 슬라이드 한 벌만 씁니다. 상세 화면은 `banner` 그림을 제목 뒤에 두고, 모든 장을 글로 이어 보여줍니다. `marp: true`, `theme: overview`, `size: 16:9`를 적고 `---`로 장을 나눕니다.

- 첫 장: `<!-- _class: project intro wide lead -->`(세로 화면은 `intro tall`)와 `_paginate: false`. overview의 프로젝트 장처럼 제목, 소개, 화면을 한 장에 둡니다. `<div class="cols">`의 첫 칸에 데모나 화면을 놓으면 글에서는 먼저, 슬라이드에서는 오른쪽에 나옵니다.
- 장이 하나뿐인 글은 글 대신 슬라이드로 열립니다. 소개만 있는 글은 앞에 `hero` 표지 장을 둡니다.
- 본문 장 위의 프로젝트 이름은 front matter의 `header`에 `title`과 같은 이름을 적으면 붙습니다. 장마다 적지 않습니다.
- 배너 그림은 `글이름.yaml`에 `banner: ../../img/projects/글이름/banner.png`로 적습니다. 첫 장의 `# 제목`은 배너와 겹치므로 글에서 `style.css`가 숨깁니다.
- 배너 그림: 1280×640. 왼쪽은 바탕색으로 비우고 그림은 오른쪽 가운데에 둡니다. `img/projects/글이름/banner.png`에 저장하고, `style.css`의 배너 목록에 밝기를 등록합니다.
- 본문 장: `**프로젝트 이름**` 다음에 `## 장 제목`을 적습니다. 머리표는 글로 볼 때 숨습니다.
- 장에서 넘친 글은 잘립니다.
- 글로 보기에는 Marp 테마가 적용되지 않습니다. 새 배치를 만들면 `style.css`의 `.deck-reading` 규칙도 함께 고칩니다.

`tags`에 `게임`이 있으면 「게임 작업물」, 없으면 「기타 작업물」에 나옵니다. 자세한 설정은 빌더의 [글 쓰기](https://github.com/chess-freak/underpromotion/blob/main/docs/writing.md) 문서에 있습니다.

## 내 컴퓨터에서 보기

push하기 전에 결과를 확인합니다. Node.js 22 이상과 인터넷 연결이 필요합니다. 저장소 폴더에서 실행합니다.

```bash
npx github:chess-freak/underpromotion preview
```

## 모아보기와 PDF

`/projects/all/`은 대표 프로젝트를 이어 읽는 제출용 페이지입니다. 메뉴에는 없고 주소로만 엽니다. 오른쪽 아래의 PDF 버튼은 지금 보는 모양(문서 A4 세로 / 슬라이드)을 내려받으며, PDF는 배포할 때 만듭니다.

표지처럼 글에 없는 장은 `docs/submit/`에 Marp 문서로 두고 `page.yaml`의 `sources`에 순서대로 적습니다. 웹에서만 보여줄 장은 `_class`에 `web-only`를 붙이면 모아보기에서 빠집니다. 프로젝트 수치나 기술이 바뀌면 `docs/submit/`의 요약도 함께 고칩니다.

- 실을 글과 순서는 `page.yaml`의 `sources`에서 고릅니다.
- 특정 장을 빼려면 그 장의 `_class`에 이름을 더하고 `exclude: [이름]`에 적습니다.
- 인쇄에는 `iframe`이 나오지 않으므로 `data-poster`에 대신 보일 그림을 적습니다. 적지 않으면 제목과 주소가 나옵니다.

`list: collection`은 빌더의 아직 출시되지 않은 main 기능입니다. 출시되면 `.github/workflows/site.yml`을 출시 버전의 SHA로 바꿉니다.
