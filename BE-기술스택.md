### 사용 기술 스택

JAVA 17

Spring Boot 3.2.2

MySQL

Spring Data JPA (+ Querydsl)

git

### 빌드 도구

gradle

로그인 기능은 어떻게?
세션 활용 → spring security 고려

---

# DB 설계
**인용 기능을 어떻게 설계할 것인가?**

→ 인용되는 게시글의 링크(id?)만 보내줄 것인가

→ 인용되는 게시글의 정보를 전부 보내줄 것인가

**유저 엔티티와 게시글 엔티티의 관계를 어떻게 설정할 것인가?**

→ 좋아요, 북마크, 조회 관계를 따로 만들 것인가

데이터베이스에서 tinyint(1) 로 flag 설정

→ 날짜 속성도 있는데 이거는 성능에 영향을 끼치지 않는가?

→ 하나의 관계에서 속성으로 넣을 것인가

---

### ER 다이어그램

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/82aaee2b-1da1-41c4-889f-aaa5540a63bc/f4a6c07c-ffbf-47ae-bc0b-a1876b8fdeb7/Untitled.jpeg)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/82aaee2b-1da1-41c4-889f-aaa5540a63bc/b64ecea5-4880-4356-8beb-ab1c490ae4e7/Untitled.png)

속성은 추후 추가될수 있으므로 공란으로