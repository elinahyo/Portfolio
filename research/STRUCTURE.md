# 연구 포트폴리오 관리 원칙

[연구 포트폴리오](README.md) · [앱용 목록](catalog.json)

## 연도와 논문

- 게재 논문은 계획 연도가 아닌 실제 발행 연도로 분류합니다.
- 논문 페이지는 `research/YYYY/<kci-id-lowercase>/README.md`에 둡니다.
- 국문·영문 제목, 저자, 학술지, 권호, 페이지, DOI, KCI ID는 공식 서지정보에 맞춥니다.
- 같은 KCI ID 또는 DOI의 논문을 중복 등록하지 않습니다. 파일 버전이나 연구 계획이 달라도 동일 논문의 게재 실적은 한 건으로 관리합니다.
- 확인되지 않은 값을 추정하지 않습니다. DOI나 호가 없는 경우 `catalog.json`에는 `null`, 문서에는 `—`로 표시합니다.

## 연도별 정렬

- GitHub 목차와 향후 홈페이지·포트폴리오 앱의 연도별 탐색은 **최신 연도부터 숫자 내림차순**으로 표시합니다.
- `catalog.json`의 `navigationSort`는 `{ "publicationYear": "desc", "planningYear": "desc" }`입니다.
- 게재 논문은 `publicationYear`, 진행 중 연구는 `planningYear`를 기준으로 정렬합니다. `years`와 `publications`는 게재 연도 내림차순, `projects`는 계획 연도 내림차순으로 관리합니다. 같은 연도 안의 기존 자료 표시 순서는 유지합니다.
- 전체 연도 탐색은 두 종류의 연도를 모아 중복을 제거한 뒤 최신순으로 표시합니다. 같은 연도의 게재 논문과 진행 중 연구는 상태를 구분합니다.
- 진행 중 연구를 무조건 맨 위에 고정하지 않습니다. 더 최신 연도의 자료가 등록되면 그 연도가 위에 옵니다.
- 자료 등록일이나 파일 수정일이 아닌 해당 연도 값으로 정렬합니다. 새 자료를 등록할 때 연구 첫 화면, 루트 README와 목록 데이터를 함께 갱신합니다.
- `research/YYYY/` 등 기존 폴더 경로를 유지하고, GitHub에서는 README의 연도별 링크를 탐색 메뉴로 사용합니다.

앱은 배열의 현재 저장 순서와 관계없이 연도별 메뉴를 다음과 같이 구성합니다. 진행 중 연구의 연도를 `years[].publicationYear`에 넣지 않습니다.

```js
const years = [...new Set([
  ...catalog.years.map((item) => item.publicationYear),
  ...catalog.projects.map((item) => item.planningYear)
])].sort((a, b) => b - a);
```

## 진행 중 연구

- 진행 중 프로젝트는 게재 논문과 별도로 관리합니다.
- `planningYear`는 프로젝트를 정리하는 계획 연도이며 `publicationYear`와 구별합니다.
- 기존 프로젝트의 주소는 유지하고 연도별 페이지에서 참조합니다.
- 게재 논문을 등록할 때에는 실제 발행 연도와 공식 식별자를 사용합니다.

## 포트폴리오 앱용 목록

`catalog.json`의 `schemaVersion`은 `1`이며, 기본 탐색 순서는 `primaryNavigation: ["publicationYear", "publication"]`입니다.

- `years`: 게재 연도별 페이지 경로와 논문 ID 목록입니다.
- `publications`: 공개된 논문 서지정보입니다. `id`는 소문자 KCI ID이며 `path`는 저장소 루트를 기준으로 한 논문 페이지 경로입니다.
- `projects`: 공개 프로젝트의 ID, 제목, 계획 연도, 상태, 기존 페이지 경로입니다. `in_progress`는 진행 중을 뜻합니다.
- JSON의 모든 `path`는 저장소 루트를 기준으로 합니다. Markdown 문서의 링크는 각 문서를 기준으로 합니다.
- 논문을 추가하거나 서지정보를 정정할 때 논문 페이지, 연도별 목록, 연구 첫 화면, `catalog.json`을 함께 갱신합니다.
