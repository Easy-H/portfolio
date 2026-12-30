# EasyH 포트폴리오

게임 프로그래머 이지헌의 포트폴리오입니다. → <https://easy-h.github.io/portfolio/>

이 저장소에는 문서만 있습니다. `main`에 push하면 GitHub Actions가 [underpromotion](https://github.com/chess-freak/underpromotion) 빌더로 사이트를 만들어 배포합니다.

## 구조

```
configure.yaml        사이트 이름, 이메일, 색
page.yaml             첫 화면의 구역과 활동 목록
docs/
├ 소개.md
└ projects/
  ├ Cross-Number.md   글. 파일 이름이 주소가 된다
  └ Cross-Number.yaml 미리보기, 썸네일, 카드 문구, 버튼
img/, video/          글에서 쓰는 그림과 영상
themes/portfolio.css  프로젝트 슬라이드의 Marp 테마
overview/             전체 요약 포트폴리오와 설계 문서. 사이트에는 나오지 않는다
```

## 프로젝트 추가하기

`docs/projects/`에 이름이 같은 `.md`와 `.yaml`을 만듭니다. 글은 슬라이드로 보여줍니다. 글 맨 위에 `marp: true`와 `theme: portfolio`를 적고, `---`로 장을 나눕니다. yaml에는 `view: slide`와 `source`를 적습니다.

```yaml
view: slide
source:
  - { src: 글이름.md, layout: tall } # 데모가 있으면 이 줄 위에 적는다
```

- 세로(`tall`) 장은 두 장씩 나란히 보이므로 데모를 포함해 짝수로 맞춥니다. 가로 데모와 영상은 `wide`로 적고 세지 않습니다.
- 장에서 넘친 글은 잘립니다. 글이 많은 장은 맨 위에 `<!-- _class: dense -->`를 적어 글자를 줄입니다.
- 게임 데모가 틀보다 크면 `style.css`의 `.demo-fit`으로 감쌉니다. 예시는 `Cross-Number.yaml`입니다.
- `view: slide`는 빌더의 베타 기능이라 워크플로가 `@main`을 부릅니다.

`tags`에 `게임`이 있으면 「게임 작업물」, 없으면 「기타 작업물」에 나옵니다. 자세한 설정은 빌더의 [글 쓰기](https://github.com/chess-freak/underpromotion/blob/main/docs/writing.md) 문서에 있습니다.

## 내 컴퓨터에서 보기

push하기 전에 결과를 확인합니다. Node.js 22 이상과 인터넷 연결이 필요합니다. 저장소 폴더에서 실행합니다.

```bash
npx github:chess-freak/underpromotion preview
```
