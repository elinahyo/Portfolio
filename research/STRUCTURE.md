# 연구 포트폴리오 관리 원칙

[연구 포트폴리오](README.md) · [앱용 목록](catalog.json)

## 연도와 논문

- 게재 논문은 계획 연도가 아닌 실제 발행 연도로 분류합니다.
- 논문 페이지는 `research/YYYY/<kci-id-lowercase>/README.md`에 둡니다.
- 국문·영문 제목, 저자, 학술지, 권호, 페이지, DOI, KCI ID는 공식 서지정보에 맞춥니다.
- 같은 KCI ID 또는 DOI의 논문을 중복 등록하지 않습니다. 파일 버전이나 연구 계획이 달라도 동일 논문의 게재 실적은 한 건으로 관리합니다.
- 확인되지 않은 값을 추정하지 않습니다. DOI나 호가 없는 경우 `catalog.json`에는 `null`, 문서에는 `—`로 표시합니다.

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
