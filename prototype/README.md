# C# / UWP GUI Prototype

2024년 스마트 미러 초기 GUI 연구 자료(`smartmirror 코드.pdf`)에서 복원한 소스입니다. 최종 MagicMirror² 시스템과 별개입니다.

| 폴더 | 구성 |
|---|---|
| list-view | 뉴스 제목 목록, CalendarView |
| text-view | 뉴스 제목 및 발행일, CalendarDatePicker |

## 기술
C#, XAML, UWP, HttpClient, Newtonsoft.Json, Ical.Net, RSS, XML

## 설정 및 실행 제한
- API_KEY, ServiceKey, icalUrl은 공개용 예시 값으로 교체했습니다. 실제 값은 로컬에서만 설정하세요.
- 원본 UWP 솔루션, 프로젝트 파일, 패키지 버전 및 Assets 이미지가 제공되지 않아 이 폴더만으로 빌드할 수 없습니다.
- XAML XML 구문 검사는 완료했으나 UWP 빌드 및 API 호출은 검증하지 않았습니다.
- PDF 줄바꿈을 복구했으며 기존 로직과 HTTP 주소, 주석은 유지했습니다. 기존 미세먼지 등급 조건 및 예외 처리에는 개선 여지가 있습니다.
