# 출석부 모듈 — 문하우스 수정버전 (attendance)

라이믹스/XE용 출석부 모듈입니다. 원본은 BJ Rambo(람보)님의 출석부 모듈이고, 여기 있는 것은 **pr_stamp 도장 스킨을 합쳐 문하우스에서 고친 판**입니다.

| 항목 | 내용 |
| --- | --- |
| 종류 | 라이믹스 모듈 (Rhymix 2.x / XE 1.8) |
| 버전 | 7.3.0 (`conf/info.xml` 기준, 2014-02-07) — 실제 수정 기준은 원본 7.2.9 |
| 설치 경로 | `/modules/attendance` |
| 자료실 | https://moonhouse.co.kr/xemy/507593 |
| 적용 예 | https://moonhouse.co.kr/attendance |
| 원저자 | BJ Rambo (https://github.com/qw5414/attendance, GPL v2) |
| 도장 스킨 | prologos (pr_stamp) |
| 수정 | 팔공산 (문하우스) |
| 라이선스 | GPL v2 |

## 문하우스 수정버전에서 달라진 점

- **default 스킨과 pr_stamp 스킨을 합쳤습니다.** default 스킨의 기본 기능에 pr_stamp의 달력·도장 기능을 넣은 형태입니다.
- `pr_stamp` 스킨에서 **달력의 날짜를 클릭하면 그날의 인사말**을 볼 수 있습니다. (이전 버전은 클릭해도 내용이 나오지 않았습니다)
- 모바일에서 보기 좋게 단순하게 수정했습니다. (`m.skins/pr_stamp`)
- 원본 모듈 전체를 올리는 대신 **수정 파일과 스킨만** 배포합니다.
- PHP 8에서 제거된 함수(`each`, `create_function`, `mysql_` 계열)를 쓰지 않는 것은 확인했으나, 모든 기능을 PHP 8.4에서 검증한 기록은 없습니다. 적용 전 테스트 사이트에서 확인하세요.

## 주요 기능 (원본)

- 출석 체크할 때 인사말을 남길 수 있습니다.
- 출석 체크 포인트를 조절할 수 있습니다.
- 개근 포인트와 정근 포인트를 설정할 수 있습니다.

## 설치

1. 원본 **출석부 모듈 7.2.9**를 먼저 설치합니다.
   (원본: https://github.com/qw5414/attendance , 자료실: https://moonhouse.co.kr/xemy/507593)
2. 이 저장소의 파일을 `/modules/attendance/` 에 **덮어씁니다.**
   - `skins/`, `m.skins/` 폴더
   - `attendance.model.php`, `attendance.view.php`
3. 게시판(또는 페이지)에서 출석부 스킨을 **pr_stamp** 로 선택합니다.
4. 관리자 > 캐시파일 재생성.

> ⚠ 압축을 풀었을 때 `attendance` 폴더 안에 또 `attendance` 폴더가 생기는 경우가 있습니다. 그대로 올리면 경로가 한 단계 어긋나 스킨 이미지가 나오지 않습니다. `/modules/attendance/` 바로 아래에 파일이 오도록 올리세요.

## 준비물 — Web Fonts 애드온

날짜 버튼과 아이콘이 제대로 나오려면 **`web_fonts` 애드온**을 설치하고 **Sexy Button**을 켜야 합니다.

- https://github.com/moonhouse-80san/web_fonts
- 애드온에서 "Sexy Button 사용"을 활성화하세요. 이 설정이 없으면 날짜 버튼이 글자만 나오고 도장이 보이지 않을 수 있습니다.

## 도장이 안 보일 때

1. `web_fonts` 애드온의 Sexy Button이 켜져 있는지 확인합니다.
2. `skins/pr_stamp/calendar.html`의 도장 부분(`<img src="./css/stamp_mh.png" ...>`) 경로를 확인합니다. 필요하면 전체 경로로 바꿔 봅니다.
   - 예: `https://내사이트/modules/attendance/skins/pr_stamp/css/stamp_mh.png`
3. 브라우저 캐시를 지우고 다시 확인합니다.

## 주의 사항

- `conf/info.xml`의 버전은 **7.3.0(2014-02-07)** 으로 원본 시절 값이 남아 있습니다. 실제로는 원본 7.2.9를 기준으로 수정한 판이므로, 모듈 목록의 버전 숫자로 최신 여부를 판단하지 마세요.
- 원본 최신 버전(람보님 배포)에 이 수정 파일을 그대로 덮어쓰면 동작하지 않을 수 있습니다. **7.2.9 기준**으로 맞춰져 있습니다.
- 출석 포인트를 쓰려면 포인트 모듈이 필요합니다.
- 이 저장소는 GPL v2를 따릅니다. 원저자(BJ Rambo)와 도장 스킨 제작자(prologos)의 표기를 지우지 마세요.

## 참고

- 원본 모듈: https://github.com/qw5414/attendance
- 도장 스킨 pr_stamp 원본: 자료실 게시물 참조
- 포인트·출석 통계를 함께 쓰려면 포인트 모듈 설정을 먼저 확인하세요.
