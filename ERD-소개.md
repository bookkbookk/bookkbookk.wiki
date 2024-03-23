## 전체적인 설명

![bookkbookk ERD](https://github.com/bookkbookk/bookkbookk/assets/115922748/17469cc7-f522-45a7-9ab6-dff87c3789d8)

BookClub -> Book -> Chapter -> Topic -> Bookmark -> Comment 순서로 엔티티 포함 관계가 있습니다.(왼쪽이 큰 집합)

<br/>

## Member, Book, BookClub사이의 관계

<img src="https://github.com/bookkbookk/bookkbookk/assets/115922748/a5311ca2-b257-4f07-b39d-7bba09917186" width="750" height="750"/>

Member, Book, BookClub 사이에 싸이클이 있습니다. Member와 BookClub 사이에는 다대다 관계, Member과 Book 사이에는 다대다 관계, 그리고 BookClub과 Book사이는 일대다 관계입니다. Member와 Book 사이에 다대대 관계는 필요 없어보입니다. Join을 하여 Member가 속해있는 BookClub의 Book을 가져오면 될 것 같습니다.

하지만 MemberBook은 Member의 책을 관리하기 위한 매핑 테이블입니다. 만약 Member가 BookClub에서 나간다면 (BookClubMember에서 레코드가 삭제된다면) Member는 자기가 읽었던 책에 대한 정보를 가져올 수 없습니다. Book이 BookClub의 하위 개념이기 때문입니다. 즉, 본인의 책을 관리할 수 없습니다. 저희는 Member가 BookClub에서 나간다고 해도 본인의 Book을 관리할 수 있어야 한다고 생각했고 이를 해결하기 위해 2가지 방안을 생각했습니다.<br/><br/>

> 1. Book의 book_club_id 칼럼을 삭제하여 Book과 BookClub을 독립적으로 만들고 매핑 테이블로 연관짓는다.
> 2. Book과 BookClub 사의의 관계를 냅두고 MemberBook 매핑 테이블을 만든다.

<br/>

1안의 장단점은 아래와 같습니다.
- 장점
  1. 책의 재사용성이 증가합니다. (여러 북클럽에서 같은 책을 사용할 때 레코드 수가 줄어듭니다.)
- 단점
  1. BookClubBook, MemberBook 매핑 테이블을 2개 만들어야 합니다.
  2. 멤버가 속한 여러 북클럽에서 같은 책을 읽었을 때, 멤버가 관리하는 책이 어떤 북클럽에서 읽는지 구분해야 합니다.

<br/>

2안의 장단점은 아래와 같습니다.
- 장점
  1. 여러 북클럽에서 같은 책을 읽어도 멤버가 책을 관리하기 편합니다.
  2. 매핑 테이블을 하나만 만들어서 구조가 간단해집니다. (MemberBook)
- 단점
  1. 북클럽이 다르면 같은 책을 읽어도 레코드가 추가됩니다.

<br/>

저희는 이 중에서 2안을 선택했습니다. 책 데이터를 재사용해서 얻는 이점보다, 구조가 복잡해지고 로직이 추가되는 단점이 크다고 생각한 것이 이유입니다.



