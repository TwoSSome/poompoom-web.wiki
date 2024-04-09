## 사용 기술 스택

JAVA 17

Spring Boot 3.2.2

MySQL

Spring Data JPA (+ Querydsl)

git

<br/>

## 빌드 도구

gradle

로그인 기능은 어떻게?
세션 활용 → spring security 고려

<br/>

---

<br/>

## DB 설계

- **인용 기능을 어떻게 설계할 것인가?**

    → 인용되는 게시글의 링크(id?)만 보내줄 것인가

    → 인용되는 게시글의 정보를 전부 보내줄 것인가

- **유저 엔티티와 게시글 엔티티의 관계를 어떻게 설정할 것인가?**

    → 좋아요, 북마크, 조회 관계를 따로 만들 것인가

    데이터베이스에서 tinyint(1) 로 flag 설정

    → 날짜 속성도 있는데 이거는 성능에 영향을 끼치지 않는가?

    → 하나의 관계에서 속성으로 넣을 것인가

<br/>

---

<br/>

## ER 다이어그램

![Untitled](https://www.notion.so/DB-74f3d14ceb7d46f1affc173f13999aa2?pvs=4#2929783fa471451b95c7364d0c44b51d)

![Untitled](https://www.notion.so/DB-74f3d14ceb7d46f1affc173f13999aa2?pvs=4#1f8ca94c136545bc851131a0d725fb68)

속성은 추후 추가될수 있으므로 공란으로