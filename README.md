# Soobin Hwang · Research website

## 이미 게시한 홈페이지에 반영하기

1. 압축을 풉니다.
2. GitHub 저장소의 **Code → Add file → Upload files**에서 `index.html`, `research.html`, `style.css`, `Soobin-Hwang-CV.pdf`를 선택합니다. 네 파일을 기존 `index.html`과 같은 위치에 올립니다.
3. **Commit changes**를 눌러 게시 브랜치(보통 `main`)에 저장합니다. GitHub Pages에 반영되면 **Home**, **Research**, **Curriculum vitae (PDF)** 링크를 열어 확인합니다.

처음 게시하는 경우에는 GitHub에 `<GitHub 사용자명>.github.io`라는 공개 저장소를 만들고, **Settings → Pages**에서 **Deploy from a branch**와 파일을 올린 브랜치의 **/(root)**를 선택합니다. [GitHub Pages 공식 안내](https://docs.github.com/en/pages/quickstart)

## 홈페이지와 CV를 함께 갱신하기

소개와 약력은 `index.html`에서, 논문과 정책 자료는 `research.html`에서 편집합니다. CV는 두 페이지를 읽어서 생성합니다. 아래 명령을 파일이 있는 폴더에서 실행한 뒤 바뀐 웹페이지와 CV PDF를 함께 저장소에 올립니다.

최초 1회 Python 환경에 필요한 패키지를 설치합니다.

```sh
python -m pip install lxml reportlab
```

문안을 수정했으면 CV를 다시 만듭니다.

```sh
python scripts/build_cv.py index.html Soobin-Hwang-CV.pdf
```
