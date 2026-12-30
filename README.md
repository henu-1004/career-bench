# CareerBench

**공고를 찾고, 필요한 기술을 익히고, 지원을 준비하는 취준 작업대.**

취업을 준비하며 저와 친구들이 공통으로 느낀 불편이 있었습니다. 채용 사이트마다 공고가 많아서, 나에게 맞는 공고 몇 개를 추리는 데도 시간과 에너지가 들었습니다.

CareerBench는 그 피로를 줄이고 싶어서 **제가 직접 쓰는 개인 도구**로 시작했습니다. 제 기준에 맞는 공고를 살펴보고, 관심 있는 공고에서 본 기술을 이어서 공부할 수 있게 만들었습니다. 직접 쓰면서 불편한 부분이 생기면 조금씩 손보고 있습니다.

[CareerBench 프로젝트 홈](https://github.com/career-bench) · [잡보드 바로 열기](https://career-bench.github.io/job-board/)

## 지금 하고 싶은 일

| | 도구 | 열기 |
| --- | --- | --- |
| **지원할 곳 추리기** | **잡보드**에서 Java/Spring 신입 공고를 추천 등급과 마감일로 보고, 관심·지원 상태를 남깁니다. | [데모](https://career-bench.github.io/job-board/) · [코드](https://github.com/career-bench/job-board) |
| **새 공고 더 찾아보기** | **공개 공고 검색**에서 기업 채용 페이지 등 별도 소스에서 모은 개발 공고를 검색하고 원문으로 이동합니다. | [데모](https://career-bench.github.io/job-collector-public/) · [수집 코드](https://github.com/career-bench/job-collector-public) |
| **공고에 나온 기술 공부하기** | **스터디덱**에서 Java, SQL, 코딩 테스트, CS 면접을 연습합니다. | [데모](https://career-bench.github.io/study-deck/) · [코드](https://github.com/career-bench/study-deck) |

## 공고 하나에서 시작하기

관심 있는 공고를 잡보드나 공개 검색에서 찾고, 카드에 표시된 기술 태그를 누르면 스터디덱에서 관련 항목을 볼 수 있습니다. [Java와 Spring Boot로 필터링된 화면](https://career-bench.github.io/study-deck/?skills=java,spring-boot)을 바로 열어볼 수도 있습니다.

## 예상 아키텍처 · 2026.12.30 초안

실선은 현재 연결이고, 점선은 앞으로 검토할 연결입니다.

```mermaid
flowchart LR
    PersonalCollector["개인 잡 수집기 · 비공개"]
    Board["잡보드<br/>Java/Spring 신입 공고 큐레이션"]
    PublicCollector["공개 수집기<br/>공개 공고 수집·정리"]
    PublicSearch["공개 공고 검색<br/>검색과 원문 확인"]
    Study["스터디덱<br/>기술·코테·CS 학습"]
    Apply["자소서랍 · 비공개<br/>지원서 준비"]

    PersonalCollector -->|"잡보드용 공고 게시"| Board
    PublicCollector -->|"별도로 수집한 공고"| PublicSearch
    Board -->|"공고의 기술 태그"| Study
    PublicSearch -->|"공고의 기술 태그"| Study
    Board -.->|"관심 공고를 지원 준비에 참고"| Apply
```

## 비공개 도구

| 레포 | 하는 일 |
| --- | --- |
| **Job Collector** (`job-collector`) | 개인 잡보드에 올릴 공고를 수집하고, 중복과 마감을 확인해 게시하는 운영 도구입니다. |
| **자소서랍** (`jasoseorap`) | 자기소개서와 지원 준비를 위한 도구입니다. 현재 계정과 개인 프로필 기능을 중심으로 개발 중입니다. |

두 레포는 비공개입니다. 위 공개 도구는 데모와 코드에서 둘러볼 수 있습니다.
