# CareerBench

**공고를 찾고, 필요한 기술을 익히고, 지원을 준비하는 취준 작업대.**

취업을 준비하면서 제 사용 방식에 맞춰 만든 개인 도구 모음입니다. 직접 써보면서 불편한 부분이 생기면 손보고, 필요에 따라 실행 속도나 비용, 사용 편의를 조금씩 개선하고 있습니다.

[CareerBench 프로젝트 홈](https://github.com/career-bench) · [잡보드 바로 열기](https://career-bench.github.io/job-board/) · [예상 아키텍처 · 2026.12.30 초안](https://github.com/henu-1004/career-bench/blob/main/docs/architecture-2026-12-30.md)

## 지금 하고 싶은 일

| | 도구 | 열기 |
| --- | --- | --- |
| **지원할 곳 추리기** | **잡보드**에서 Java/Spring 신입 공고를 추천 등급과 마감일로 보고, 관심·지원 상태를 남깁니다. | [데모](https://career-bench.github.io/job-board/) · [코드](https://github.com/career-bench/job-board) |
| **새 공고 더 찾아보기** | **공개 공고 검색**에서 기업 채용 페이지 등 별도 소스에서 모은 개발 공고를 검색하고 원문으로 이동합니다. | [데모](https://career-bench.github.io/job-collector-public/) · [수집 코드](https://github.com/career-bench/job-collector-public) |
| **공고에 나온 기술 공부하기** | **스터디덱**에서 Java, SQL, 코딩 테스트, CS 면접을 연습합니다. | [데모](https://career-bench.github.io/study-deck/) · [코드](https://github.com/career-bench/study-deck) |

## 공고 하나에서 시작하기

관심 있는 공고를 잡보드나 공개 검색에서 찾고, 카드에 표시된 기술 태그를 누르면 스터디덱에서 관련 항목을 볼 수 있습니다. [Java와 Spring Boot로 필터링된 화면](https://career-bench.github.io/study-deck/?skills=java,spring-boot)을 바로 열어볼 수도 있습니다.

## 비공개 도구

| 레포 | 하는 일 |
| --- | --- |
| **Job Collector** (`job-collector`) | 개인 잡보드에 올릴 공고를 수집하고, 중복과 마감을 확인해 게시하는 운영 도구입니다. |
| **자소서랍** (`jasoseorap`) | 자기소개서와 지원 준비를 위한 도구입니다. 현재 계정과 개인 프로필 기능을 중심으로 개발 중입니다. |

두 레포는 비공개입니다. 위 공개 도구는 데모와 코드에서 둘러볼 수 있습니다.
