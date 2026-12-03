# GitHub·포트폴리오 앱 공통 구조

[수업 포트폴리오](README.md) · [공통 목록 데이터](catalog.json)

## 1. 탐색 순서

기본 탐색은 **수업 포트폴리오 → 연도 → 학기 → 교과목 → 학생 결과물 목록 → 작품 상세**입니다.

교과목별 탐색은 **교과목 → 연도·학기 선택 → 동일한 학생 결과물 목록**입니다. 두 경로는 같은 개설 기록과 작품을 참조합니다.

## 2. 원본 경로

작품의 기준 위치는 `courses/{academicYear}/semester-{semester}/{courseId}/works/{workId}/README.md`입니다.

- 연도 목록: `courses/README.md`
- 학년도: `courses/{academicYear}/README.md`
- 학기: `courses/{academicYear}/semester-{semester}/README.md`
- 교과목의 해당 학기 소개: `courses/{academicYear}/semester-{semester}/{courseId}/README.md`
- 학생 결과물 목록: 위 교과목 폴더의 `works/README.md`
- 교과목별 연도 목록: `courses/by-course/{courseId}/README.md`

팀은 필수 경로 계층으로 두지 않습니다. 작품마다 개인·팀 여부와 해당 학기 제작 주체를 연결하여 편성 변화에 대응합니다.

## 3. 앱에서 읽을 데이터

`catalog.json`에는 다음 정보를 구분하여 기록합니다. 현재 앱 실행 코드와 화면은 포함하지 않습니다.

| 구분 | 주요 필드 | 역할 |
|---|---|---|
| 교과목 | `courses[].id`, `name`, `defaultSemester`, `description`, `indexPath` | 여러 연도에 공통으로 쓰는 교과목 정보 |
| 개설 기록 | `offerings[].id`, `courseId`, `academicYear`, `semester`, `courseName`, `status`, `path`, `worksPath`, `groups` | 특정 연도·학기에 실제로 개설·운영하는 교과목 |
| 작품 | `works[].id`, `offeringId`, `title`, `creatorType`, `groupId`, `contributors`, `summary`, `path`, `thumbnailUrl`, `links` | 한 개설 기록에 속한 학생 결과물 |

작품의 필수 연결 정보는 `id`, `offeringId`, `title`, `creatorType`, `path`입니다. `creatorType`은 `individual` 또는 `team`을 사용합니다. `groupId`는 팀 작품에 필요할 때 기록하며, 소속 개설 기록의 `groups` 안에서 찾습니다.

`groups`는 개설 기록마다 `id`, `name`을 가진 항목으로 관리합니다. 현재 빈 배열은 포트폴리오에 편성 정보를 아직 등록하지 않았다는 뜻입니다. 실제 수강 인원이나 팀 수가 0명·0개라는 뜻이 아닙니다.

`contributors`에는 작품 참여자의 연결 식별자와 표시 이름, 담당 역할을 기록할 수 있습니다. 학생 개인 포트폴리오도 같은 작품 ID와 원본 경로를 참조합니다.

앱에서는 다음 순서로 목록을 구성합니다.

1. `academicYears`에서 학년도를 선택합니다.
2. `semesters`에서 1학기 또는 2학기를 선택합니다.
3. 선택한 연도·학기에 해당하는 `offerings`를 표시합니다.
4. 선택한 개설 기록의 ID와 `works[].offeringId`를 대조하여 작품을 표시합니다.
5. 교과목별 연도 보기는 같은 `courseId`의 `offerings`를 모아 보여줍니다.

GitHub 목차와 앱의 목록을 바꿀 때는 `catalog.json`과 관련 README의 링크·표시 내용을 함께 갱신합니다.

## 4. 다음 학기와 교과 개편 처리

- 같은 교과목을 다음 연도에도 운영하면 교과목 ID를 유지하고 새 개설 기록을 추가합니다.
- 새 개설 기록의 학생·팀 정보와 작품 목록은 새로 등록합니다. 이전 학기 편성을 자동 복제하지 않습니다.
- 작품 ID는 전체 목록에서 중복되지 않도록 개설 기록 ID를 포함합니다.
- 교과목의 기본 편성 학기는 개편 전까지 기준값으로 사용하되, 실제 연도별 개설 기록을 먼저 확인합니다.
- `courseName`은 해당 개설 기록의 교과목명입니다. 현재 교과목의 명칭이 바뀌어도 과거 기록을 일괄 변경하지 않습니다.
- 교과 정체성이 달라지는 개편은 별도 교과목 ID로 관리할 수 있습니다. 과거 개설 기록과 작품은 보존합니다.
- 확인되지 않은 연도·교과목·학생 작품은 실적으로 만들지 않습니다.

## 5. 현재 등록 상태

2027학년도 1학기 창업실습·XR 콘텐츠 스튜디오·3D 크리에이티브 디자인 1·AI 내러티브 설계와 2학기 캡스톤디자인을 `planned` 상태로 등록했습니다. 현재 `works`는 빈 배열이며, 실제 결과물이 등록되면 해당 학기 목록에 연결합니다.
