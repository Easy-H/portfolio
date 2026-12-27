# EasyH 포트폴리오

게임 프로그래머 이지헌의 포트폴리오입니다. → <https://easy-h.github.io/portfolio/>

이 저장소에는 문서만 있습니다. `main`에 push하면 GitHub Actions가 [Underpromotion](https://github.com/chess-freak/underpromotion) 빌더로 사이트를 만들어 배포합니다.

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
overview/             전체 요약 포트폴리오와 설계 문서. 사이트에는 나오지 않는다
```

## 프로젝트 추가하기

`docs/projects/`에 이름이 같은 `.md`와 `.yaml`을 만듭니다. 글에서 `---`는 카드를 나누고(위에 빈 줄 필요), 각 카드의 첫 제목이 카드 제목이 됩니다.

`tags`에 `게임`이 있으면 「게임 작업물」, 없으면 「기타 작업물」에 나옵니다. 자세한 설정은 빌더의 [글 쓰기](https://github.com/chess-freak/underpromotion/blob/main/docs/writing.md) 문서에 있습니다.

## 내 컴퓨터에서 보기

Node.js 22 이상이 필요합니다.

```bash
npx github:chess-freak/underpromotion preview
```
