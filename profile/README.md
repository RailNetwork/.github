# RailNetwork

> 철도에 대해 알고 싶었던 정보를 한 눈에.

크로스플랫폼을 지원하는 철도 정보 어플리케이션입니다.

[공식 홈페이지](https://railnetwork.kr/)

## 서비스

| 서비스 | 내용 | 플랫폼 |
| --- | --- | --- |
| RailNetwork | 수도권 전철 운행 상황을 보여 주는 앱(한국어·영어·일본어) | iOS(Apple Watch 포함), Android |
| RailNetwork Japan | 일본 노선 앱. 앱과 서버 모두 개발 중입니다. | iOS(내부 테스트 중) |
| [소개 사이트](https://railnetwork.kr/) | 서비스 소개, 앱 다운로드, 문의, 개인정보 처리방침 | 웹 |

## 화면

<table>
  <tr>
    <td align="center"><img src="imgs/screen-home.png" width="220" alt="홈 화면: 서울역 1호선 양방향 실시간 도착과 지연, 가까운 역, 노선 목록"><br>실시간 도착</td>
    <td align="center"><img src="imgs/screen-map.png" width="220" alt="지도 화면: 수도권 노선 위 실시간 열차 위치"><br>실시간 열차 지도</td>
  </tr>
  <tr>
    <td align="center"><img src="imgs/screen-timetable.png" width="220" alt="시간표 화면: 서울역 1호선 시간대별 열차와 지연"><br>역 시간표와 지연</td>
    <td align="center"><img src="imgs/screen-route.png" width="220" alt="경로 화면: 서울역에서 강남까지 최소환승 경로와 지도"><br>경로 상세</td>
  </tr>
</table>

## 기여자

### pyrimidine02

- [GitHub](https://github.com/pyrimidine02)
- RailNetwork Japan iOS 앱 개발 (Swift)
- RailNetwork Japan 백엔드 개발 (Go)
- RailNetwork 앱(Flutter)과 서버(TypeScript) 주력 개발
- Oracle Cloud Kubernetes 인프라 구성 (Terraform, Argo CD)

### 2p31-1

- [GitHub](https://github.com/2p31-1)
- Flutter 프론트엔드 개발 전담 (AOS, iOS 크로스플랫폼)
- 알고리즘 기획
- 각종 데이터 정제 Python 스크립트 작성

### hjs0410hc

- [GitHub](https://github.com/hjs0410hc)
- Express 백엔드 개발 전담
- Oracle Cloud 인프라 구성 및 관리 (Linux+Nginx)
- CI/CD 구축 (Jenkins)

## 기능

<details>
  <summary>프론트엔드</summary>

- 지도와 배선도 위 실시간 열차 위치
- 역별 시간표와 도착 예정 시각
- 운행 정보
- 경로 검색과 실시간 운행 안내
- 하차 알림
- 장애·지연 알림
- 편성 정보와 편성 제보
- 노선·역 즐겨찾기
- 홈 위젯, Apple Watch 앱

</details>

<details>
  <summary>백엔드</summary>

- 열차별 실시간 지연 시간 계산
- 사용자 제보로 열차 편성 정보 갱신
- 열차 운행 기록 저장
- 지연을 반영한 경로 검색
- 앱 알림 발송

</details>

RailNetwork Japan은 앱과 서버 모두 개발 중입니다.
