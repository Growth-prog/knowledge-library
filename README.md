# 지식서가 · Knowledge Library

HTML 학습자료를 주제별로 등록하고 검색·열람하는 미니멀한 정적 디지털 도서관입니다.

## 책 추가 방법

1. 공개 가능 여부와 제3자 자료의 재배포 권리를 확인합니다. 개인·회사 기밀, 접근 키, 원본 비공개 자료는 GitHub Pages에 게시하지 않습니다.
2. 독립적인 HTML을 `books/<영문-slug>/index.html`에 추가합니다. 이미지·스크립트 등 상대경로 의존성이 있으면 같은 책 폴더 안에 배치하고 확인합니다. HTML의 기존 디자인과 기능은 보존합니다. 원본이 이미 서가에 등록됐다면 기존 경로를 유지합니다.
3. `catalog.json`의 `books` 배열에 아래 형식으로 추가합니다. 제목, 설명, 주제, 키워드는 공개되는 정보입니다. 등록 전 전체 데이터의 기존 레코드를 보존합니다.

```json
{
  "id": "example-slug",
  "kind": "book",
  "title": "학습 제목",
  "category": "재무·회계",
  "description": "짧은 학습 내용 및 주요 기능",
  "cover": "표지에 표시할 짧은 제목",
  "added": "YYYY-MM-DD",
  "path": "books/example-slug/",
  "tags": ["키워드"]
}
```

4. GitHub Pages의 배포 성공 및 공개 URL에서 책 열람, 검색, 분류, 원래 상호작용을 실제 확인합니다.

`index.html`은 서가, `catalog.json`은 목록 데이터, `books/welcome/index.html`은 이용 안내입니다. 별도 서버·DB·계정 정보가 필요 없습니다. 북마크나 학습 진도는 각 책이 자체적으로 제공할 수 있습니다.
