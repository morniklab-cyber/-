# 아웃바운드 고객 조사 PWA (21~25팀)

릴에이블 3.0 · 릴 토니노 람보르기니 아웃바운드 고객 조사 현장 기록 웹앱입니다.

- 주소: https://morniklab-cyber.github.io/outbound-scanner/
- Android Chrome: 메뉴 → **홈 화면에 추가**로 앱처럼 설치 (PWA)
- [입력] 탭: 1~15번 문항 기록. 8번 이전 사용 스틱은 507개 제품 검색·바코드 카메라 스캔 지원
- [트렌드] 탭: 이 기기 기록 + 구글 시트 전체 시트(실시간) 집계
- [내역] 탭: 저장 내역 · CSV 저장 · **시트 연동 설정**(Apps Script 웹 앱 URL 붙여넣기)
- 시트 연동 전이거나 오프라인이면 기기에 저장되고, [미전송 재전송]으로 나중에 전송합니다.

## 파일
| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 본체 (507개 제품 DB 내장, 단일 파일) |
| `manifest.json`, `icon-192.png`, `icon-512.png`, `sw.js` | PWA 설치·오프라인 셸 |
| `.nojekyll` | GitHub Pages Jekyll 비활성화 |

구글 시트 백엔드는 저장소 밖의 `Code.gs`를 Apps Script에 붙여넣어 웹 앱으로 배포합니다.
