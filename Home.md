# 🥇 Waiting Catch!!🥇 
<br><br>
    사용자가 설정한 지역주변의 레스토랑 줄서기 및 관리를 용이하게 해주는 어플입니다.
    REST API형 서버로 대용량 트래픽에도 견고한 애플리케이션을 만드는데 목적을 두고 개발했습니다.


## View
ProtoType
백엔드 로직에 집중하기 위해 화면은 프로토타입으로 디자인했습니다.

Kakao Oven 을 이용한 프로토타입 : [화면 디자인 바로가기](https://ovenapp.io/view/TbzPHsN5Vo0pmflAnMaamPW0nklduTSo/)

화면설계 이미지 : [WIKI 화면설계](https://github.com/f-lab-edu/event-recommender-festa/wiki/%ED%99%94%EB%A9%B4%EC%84%A4%EA%B3%84)


## Usecase<br>
[usecase 바로가기](https://github.com/mitoconcrete/waiting-catch-project/wiki/Use-Case)
<br>

## DB ERD<br>
![FinalProject](https://user-images.githubusercontent.com/83831110/220526975-21451a53-93f4-4911-9b31-37e8a65a10da.png)


### :diamond_shape_with_a_dot_inside: PR 규칙

- 브랜치는 develop을 기반으로 생성하고, 도메인 단위로 생성하고 PR을 요청합니다. feature/도메인명 (영어로)<br>
- [Github Project](https://github.com/users/mitoconcrete/projects/6/views/1)를 사용 : New: 새로운기능, Ready: 만들어야하는 기능, In progress: 만들고 있는 기능,<br> In review: 리뷰 중인 기능, Done: 끝난기능 으로 나누어 분업화 한다.
- commit은 C/R/U/D 기능단위로 묶고 [커밋분류] #이슈번호 커밋메시지 형식으로 만든다. ex:[feat] #1 로그인 기능을 추가합니다.
- 모든 PR은 반드시 지정한 리뷰어에게 코드리뷰를 받아야만 합니다. 
- 리뷰어 중 모든 리뷰어의  `Approve` 를 받아야 `Merge pull request` 를 할 수 있습니다.
- 모든 PR은 Github Action의 CI/CD를 통과하고 통과가 되어야 `Merge pull request` 된다.
<br>

상세 API 스펙 바로가기
[고객 API 명세서](https://docs.google.com/spreadsheets/d/1Hhjp6eKlJxv6ZLsFz1xe50t-xMe478o5_Je7RIvn1YA/edit#gid=0) : 고객에 관한 API
[판매자 API 명세서](https://docs.google.com/spreadsheets/d/1Hhjp6eKlJxv6ZLsFz1xe50t-xMe478o5_Je7RIvn1YA/edit#gid=787721886) : 판매자에 관한 API
[관리자 API 명세서](https://docs.google.com/spreadsheets/d/1Hhjp6eKlJxv6ZLsFz1xe50t-xMe478o5_Je7RIvn1YA/edit#gid=1180646390) : 관리자에 관한 API

