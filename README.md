## Skills
| 분야 | 기술 |
|---|---|
| Language | ![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| Backend | ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Batch](https://img.shields.io/badge/Spring%20Batch-6DB33F?style=flat-square&logo=spring&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white) ![Exposed](https://img.shields.io/badge/Exposed-000000?style=flat-square) |
| Frontend | ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) |
| Data | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white) ![Valkey](https://img.shields.io/badge/Valkey-6983FF?style=flat-square) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) |
| Infra | ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white) |
| Monitoring | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) |
| Test | ![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white) ![AssertJ](https://img.shields.io/badge/AssertJ-3B3B3B?style=flat-square) ![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white) |
## Open Source
### FasterXML/jackson-databind
- `DefaultTyping.NON_FINAL_AND_RECORDS` 옵션 제안 및 구현 (Jackson 3.1 반영)
	- Issue [#5223](https://github.com/FasterXML/jackson-databind/issues/5223#issuecomment-3842480034) · PR [#5645](https://github.com/FasterXML/jackson-databind/pull/5645)
	- 관련문서: https://getupnote.com/share/notes/g8zMTHQ9QiYo7OZfXcpZXt0B49u1/01a2112d-9386-715f-bc9a-361221f5c925
### assertj/assertj
- `ignoringCollectionOrder` 사용 시 기대값에 중복 요소가 있으면 실패해야 할 검증이 통과하던 버그 수정 (3.28.0)
	- Issue [#4228](https://github.com/assertj/assertj/issues/4228) · PR [#4239](https://github.com/assertj/assertj/pull/4239)
- soft assertion 실패 시 커스텀 assertion 호출 위치를 추적할 수 없던 문제 해결 (4.0.0-M2)
	- Issue [#4040](https://github.com/assertj/assertj/issues/4040) · PR [#4048](https://github.com/assertj/assertj/pull/4048)
- `BigInteger`, `BigDecimal`에 빠져 있던 `isNotEqualTo(String)`을 추가해 `isEqualTo`와의 API 불일치 수정
	- Issue [#4022](https://github.com/assertj/assertj/issues/4022) · PR [#4032](https://github.com/assertj/assertj/pull/4032), [#4132](https://github.com/assertj/assertj/pull/4132)
- 중첩 클래스 검증용 `hasEnclosingClass`, `hasNoEnclosingClass` assertion API 추가
	- Issue [#4343](https://github.com/assertj/assertj/issues/4343) · PR [#4350](https://github.com/assertj/assertj/pull/4350)
### apache/gravitino
- distribution이 없을 때 CLI 출력이 어색하게 나오던 문제 개선
	- Issue [#8730](https://github.com/apache/gravitino/issues/8730) · PR [#9066](https://github.com/apache/gravitino/pull/9066)
## Education
- SSAFY 16기 (삼성 청년 SW·AI 아카데미) · 2026.07 ~
- 구름톤 DEEP DIVE 백엔드 3회차 (kakao x goorm) · 2025.02 ~ 2025.09
## Certificates
- CKA (Certified Kubernetes Administrator) · 2026.09
- 정보처리기사 · 2025.12
- SQLD (SQL 개발자) · 2025.06
