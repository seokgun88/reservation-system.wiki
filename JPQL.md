#### JPQL (Java Persistence Query Language)
> * JPA는 복잡한 검색 조건을 사용해서 **엔티티 객체를 조회할 수 있는 다양한 쿼리 기술**을 지원함
> * Criteria, QueryDSL 등은 JPQL을 편리하게 사용하도록 도와주는 기술

## 2. JPQL
### ■ 기본 문법과 쿼리 API
- SQL과 비슷하게 SELECT, UPDATE, DELETE문을 사용할 수 있음
- INSERT문은 없음 → EntityManager.persist() 메소드 사용
#### JPQL 문법
~~~ java
select_문 :: =
    select_절
    from_절
    [where_절]
    [groupby_절]
    [having_절]
    [orderby_절]

update_문 :: = update_절 [where_절]

delete_문 :: = delete_절 [where_절]
~~~
#### SELECT 문
~~~ java
SELECT m FROM Member AS m WHERE m.username = 'Hello'
~~~
- SELECT, FROM, AS 같은 JPQL 키워드는 대소문자를 구분하지 않음
##### 엔티티 이름
- JPQL에서 사용한 Member는 클래스 명이 아니라 엔티티 명임
- 엔티티 명은 @Entity(name = "xxx")로 지정할 수 있음
- 지정하지 않으면 **클래스 명이 기본값**
- 엔티티명을 기본값(클래스 명)으로 사용하는 것을 추천

##### 별칭은 필수
- **JPQL은 별칭을 필수로 사용**해야함
- 'AS'는 생략 가능
~~~ java
//잘못된 문법
SELECT username FROM Member m // username → m.username으로 고쳐야함
~~~
### ■ TypeQuery, Query
JPQL을 실행하려면 쿼리 객체를 만들어야함
#### 쿼리 객체
- TypeQuery
   - 반환할 타입이 명확한 경우
- Query
   - 반환 타입이 명확하지 않은 경우
   - SELECT 절의 조회 대상이 둘 이상이면 Object[] 반환
   - SELECT 절의 조회 대상이 하나면 Object를 반환
#### TypeQuery 사용
~~~ java
TypeQuery<Member> query = em.createQuery("SELECT m FROM Memeber m", Member.class);

List<Memeber> resultList = query.getResultList();
for (Member member : resultList) {
    System.out.println("member = " + member);
}
~~~
#### Query 사용
##### 결과가 1개
~~~ java
String jpql1 = "SELECT m.username from Member m";

Query result = em.createQuery(jpql1);
List resultList = result.getResultList();

for (Object object : resultList) {
    String username = (String) object;

    System.out.println("1 = " + username);
}
~~~
##### 결과가 2개 이상
~~~ java
String jpql1 = "SELECT m.username, m.age from Member m";

Query result = em.createQuery(jpql1);
List resultList = result.getResultList();

for (Object object : resultList) {
    Object[] objects = (Object[]) object;

    System.out.println("1 = " + objects[0]);
    System.out.println("2 = " + objects[1]);
}
~~~
##### **타입 변환이 필요 없는 TypeQuery를 사용하는 것이 더 편리**
#### 결과 조회
- query.getResultList()
- 결과가 없으면 빈 컬렉션 반환
- query.getSingleResult()
- 결과가 정확히 하나일 때 사용
- 결과가 없으면 예외 발생 : NoResultException
   - 1개보다 많으면 : NonUniqueResultException
   - 주의 필요
### ■ 파라미터 바인딩
#### 이름 기준 파라미터
- 앞에 ":"을 사용함
- 이름 기준 파라미터 사용
~~~ java
String usernameParam = "User1";

// 파라미터
TypeQuery<Member> query = em.createQuery("SELECT m FROM Member m WHERE m.username = :username", Member.class);

query.setParmeter("username", usernameParam);
List<Member> resultResult = query.getResultList();

// 파라미터 메소드 체인
List<Member> members = em.createQuery("SELECT m FROM Member m WHERE m.username =:username", Member.class)
                            .setParameter("username", usernameParam)
                            .getResultList();
~~~
#### 위치 기준 파라미터
- "?" 다음에 위치 값을 주면 됨
- 위치 값은 **1부터 시작**
- 위치 기준 파라미터
~~~ java
List<Member> members = em.createQuery("SELECT m FROM Member m WHERE m.username =?1", Member.class)
                            .setParameter(1, usernameParma)
                            .getResultList();
~~~
> 위치 기준 파라미터 방식 보다는 **이름 기준 파라미터 바인딩 방식을 사용하는 것이 더 명확함**

### ■ 프로젝션
- SELECT절에 조회할 대상을 지정하는 것
- 대상 : 엔티티, 임베디드 타입, 스칼라 타입(숫자, 문자 등 기본 데이터)
#### 엔티티 프로젝션
- 조회한 엔티티는 **영속성 컨텍스트**에서 관리됨
~~~ sql
SELECT m FROM Member m
SELECT m.team FROM member m
~~~

#### 임베디드 타입 프로젝션
- 엔티티와 거의 비슷
- 조회의 시작점이 될 수 없음
~~~ java
//잘못된 쿼리
String query = "SELECT a FROM Address a";
~~~
~~~ java
String query = "SELECT o.address FROM Order o";
List<Address> address = em.createQuery(query, Address.class).getResultList();
~~~
- **임베디드 타입은 엔티티 타입이 아닌 값 타입**
- **영속성 컨텍스트에서 관리되지 않음**

#### 스칼라 타입 프로젝션
- 기본 데이터 타입
~~~ java
List<String> username = em.createQuery("SELECT username FROM Member m", String.class).getResult();
~~~
- 중복 제거 : DISTICT
~~~ sql
SELECT DISTICT username FROM Member m
~~~
- 통계 쿼리 가능
~~~ java
Double orderAmountAvg = em.createQuery("SELECT AVG(o.orderAmount) FROM Order o", Double.class).getSingleList();
~~~

#### 여러 값 조회
- 프로젝션에 여러 값을 선택하면 TypeQuery를 사용할 수 없고 **Query**를 사용해야 함
~~~ java
Query query = em.createQuery("SELECT m.username, m.age FROM Member m");
List result = query.getResultList();

Iterator = iterator = resultList.iterator();
while (iterator.hasNext()) {
    Object[] row = (Object[]) iterator.next();
    String username = (String) row[0];
    Integer age = (Integer) row[1];
~~~
- 제너릭으로 좀 더 편하게
   - 조회한 엔티티는 영속성 컨텍스트에서 관리됨
~~~ java
List<Object[]> resultList = 
                em.createQuery("SELECT o.member, o.product, o.orderAmount FROM Order o").getResultList();

for (Object[] row : resultList) {
    Member member = (Memeber) row[0];    // 엔티티
    Product product = (Product) row[1];  // 엔티티
    int orderAmount = (Integer) row[2];  // 스칼라
}
~~~
#### NEW 명령어
- 실제 개발에서 Object[]를 직접 사용하지 않고 DTO 형태의 의미있는 객체로 변환해서 사용
- 샘플 UserDTO
~~~ java
public class UserDTO {
    private String username;
    private int age;

    public UserDto(String username, int age) {
        this.username = username;
        this.age = age;
    }
    ...
}
~~~
- 명령어 사용
   - **New 명령어**를 사용한 클래스로 TypeQuery를 사용할 수 있어 지루한 객체 변환 작업을 줄일 수 있음
~~~ java
TypeQuery<UserDTO> query = 
        em.createQuery("SELECT new jpabook.jpql.UserDTO(m.username, m.age) FROM Member m", UserDTO.class);
List<UserDTO> resultList = query.getResultList();
~~~
- 주의사항
   - 패키지 명을 포함한 전체 클래스 명을 입력해야 함
   - 순서와 타입이 일치하는 생성자가 필요함

### ■ 페이징 API
#### JPA는 페이징을 두 API로 추상화
- setFirstResult(int startPosition): 조회 시작 위치(0부터)
- setMaxResults(int maxResult): 조회할 데이터 수
~~~ java
TypeQuery<Member> query = em.createQuery("SELECT m FROM Member m ORDER BY m.username DESC", Member.class);

// 11 ~ 30, 20건
query.setFirstResult(10);
query.setMaxResult(20);
query.getResultList();
~~~

### ■ 집합과 정렬
집합 함수와 함께 통계 정보를 구할 때 사용
~~~ java
SELECT
    COUNT(m),      // 회원 수
    SUM(m.age),    // 나이 합
    AVG(m.age),    // 나이 평균
    MAX(m.age),    // 최대 나이
    MIN(m.age)     // 최소 나이
FROM Member m
~~~
#### 집합 함수 사용시 주의 사항
- NULL 값은 무시(통계에 잡히지 않음)
- 값이 없는데 SUM, AVG, MAX, MIN 함수를 사용하면 NULL이 됨(단, COUNT는 0)
- DISTINCT를 집합 함수에 사용해서 중복된 값을 제거하고 나서 집합을 구할 수 있음
~~~ java
SELECT COUNT( DISTINCT m.age ) FROM Member m
~~~
- DISTINCT를 COUNT에 사용시 임베디드 타입은 지원하지 않음
#### GROUP BY, HAVING
- GROUP BY: 특정 그룹끼리 묶어줌
- HAVING: GROUP BY와 함께 사용, GROUP BY로 그룹화한 통계 데이터를 기준으로 필터링
~~~ java
SELECT t.name, COUNT(m.age), SUM(m.age), AVG(m.age), MAX(m.age), MIN(m.age)
FROM Member m LEFT JOIN m.team t
GROUP BY t.name
HAVING AVG(m.age) >= 10
~~~
#### 정렬(ORDER BY)
~~~ java
SELECT m FROM Member m ORDER BY m.age DESC, m.username ASC
~~~
- ASC: 오름차순(기본 값)
- DESC: 내림차순

### ■ JPQL 조인
#### 내부 조인
- INNER JOIN 사용, INNER 생략 가능
- 연관 필드를 사용하여 조인
~~~ java
String teamName = "팀A";
String query = "SELECT m FROM Member m INNER JOIN m.team t WHERE t.name = :teamName";

List<Member> members = em.createQuery(query, Member.class)
                             .setParameter("teamName", teamName)
                             .getResultList();
~~~
- 잘못된 경우
~~~ java
FROM Member m JOIN Team t   // 오류
~~~
#### 외부 조인
~~~ java
SELECT m
FROM Member m LEFT [OUTER] JOIN m.team t
~~~~
- OUTER는 생략 가능, 보통 LEFT JOIN으로 사용
#### 컬렉션 조인
일대다 관계, 다대다 관계처럼 컬렉션을 사용하는 곳에 조인
- [회원 → 팀]으로의 조인은 다대일 조인, **단일 값 연관 필드(m.team)** 사용
- [팀 → 회원]은 반대로 일대다 조인, **컬렉션 값 연관 필드(m.members)** 사용
#### 세타조인
- 세타 조인은 내부 조인만 지원
- 전혀 관계 없는 엔티티도 조회 가능
~~~ java
// JPQL
SELECT COUNT(m) FROM Member m, Team t
WHERE m.username = t.name                // Member.username과 Team.name은 관계 없음

// SQL
SELECT COUNT(m.id)
FROM Member m CROSS JOIN Team t
WHERE m.username = t.name
~~~
#### JOIN ON절(JPA 2.1)
- JPA2.1부터 조인할 때 ON절을 지원, 조인 대상을 필터링하고 조인할 수 있음
- 내부 조인의 ON 절은 WHERE절과 결과가 같음
- 보통 ON절은 외부 조인에 사용
~~~ java
// JPQL
SELECT m, t FROM MEMBER m LEFT JOIN m.team t ON t.name = 'A'

// SQL
SELECT m.*, t.*
FROM Member m
LEFT JOIN Team t ON m.team_id = t.id and t.name = 'A'
~~~
### ■ 페치 조인
- **JPQL에서 성능 최적화를 위해 제공하는 기능**(SQL의 조인 종류 아님)
~~~
패치 조인 ::= [ LEFT [OUTER] | INNER ] JOIN FETCH 조인 경로
~~~
#### 엔티티 페치 조인
회원 엔티티를 조회하면서 연관된 팀 엔티티도 함께 조회
- 일반적인 JPQL 조인과 다르게 별칭 없음(별칭 사용 불가)
~~~ java
// JPQL
SELECT m
FROM Member m JOIN FETCH m.team

// SQL
SELECT m.*, t.*
FROM Member m
INNER JOIN Team t ON m.team_id = t.id
~~~
- JPQL을 사용하는 페치 조인
   - 회원과 팀을 지연 로딩 설정
      - 회원 조회시 페치 조인을 사용해서 팀을 함께 조회
      - 연관된 팀 엔티티는 프록시가 아닌 실제 엔티티
      - 지연 로딩이 일어나지 않음
      - 실제 엔티티이므로 회원 엔티티가 준영속 상태가 되어도 팀 조회 가능
~~~ java
String jpql = "SELECT m FROM Member m JOIN FETCH m.team";

List<Member> members = em.createQuery(jpql, Member.class).getResult();

for(Member member : members) {
    System.out.println("username = " + member.getUserName() + " teamname = " + member.getTeam().getName());
    ...
}

//결과
username = user1, teamname = teamA
username = user2, teamname = teamA
username = user3, teamname = teamB
~~~
- 페치 조인의 특징과 한계
   - 별칭을 줄 수 없음
   - 둘 이상의 컬렉션을 페치할 수 없음
   - 페이징 API를 사용할 수 없음

### ■ 경로 표현식
.(점)을 찍어 객체 그래프를 탐색하는 것
~~~ java
SELECT m.username
FROM Member m
    JOIN m.team t
    JOIN m.orders o
WHERE t.name = '팀A'
~~~
m.username, m.team, m.orders, t.name 모두 경로 표현식
#### 실수 - 컬렉션 값에서 경로 탐색 시도
~~~ java
SELECT t.members FROM Team t             // 성공
SELECT t.members.username from Team t    // 실패
~~~
컬렉션에서 경로 탐색 하려면
~~~ java
SELECT m.username FROM Team t JOIN t.members m  // 컬렉션에 새로운 별칭
~~~
SIZE라는 특별한 기능 사용
~~~ java
SELECT t.members.size FROM Team t
~~~
#### 서브 쿼리
SQL처럼 서브 쿼리 지원
~~~ java
SELECT m FROM Member m
WHERE m.age > (SELECT AVG(m2.age) FROM Member m2
~~~
### ■ 조건식
#### 타입 표현
|종류|예제|
|---|---|
|문자|'HELLO', 'Hi'|
|숫자|10L, 10D, 10F|
|날짜|{d'2017-08-31'}|
|타임|{t'10-11-11'}|
|DATETIME|{ts'2017-08-31 10-11-11.123'}|
|Enum|jpabook.MemberType.Admin|
|엔티티 타입|TYPE(m)=Member|

#### Between, IN, Like, Null
- Between
~~~ java
SELECT m FROM Member m
WHERE m.age BETWEEN 10 AND 20
~~~
- IN 식
~~~ java
SELECT m FROM Member m
WHERE m.username IN ('회원1', '회원2')
~~~
- Like 식
~~~ java
SELECT m FROM Member m
//중간에 '원'이 들어간 회원
WHERE m.username LIKE '%원%'

WHERE m.username LIKE '회원%'

WHERE m.username LIKE '%회원'

// 회원A, 회원1
WHERE m.username LIKE '회원_'

// 회원3
WHERE m.username LIKE '__3'
~~~
- NULL 비교식
~~~ java
WHERE m.username IS NULL
WHERE NULL = NULL           // 거짓
WHERE 1 = 1                 // 참
~~~
#### 컬렉션 식
- 컬렉션은 컬렉션 식 이외에 다른 식을 사용할 수 없음
~~~ java
// JPQL: 주문이 하나라도 있는 회원 조회
// 빈 컬렉션 비교
SELECT m FROM Member m
WHERE m.orders IS NOT EMPTY

// 컬렉션 식이 아닌 경우
SELECT m FROM Member m
WHERE m.orders IS NULL        // 오류

// 컬렉션 멤버 식
// [NOT] MEMBER [OF] 컬렉션 값 연관 경우
SELECT t FROM Team t
WHERE :memberParam MEMBER OF t.members
~~~
#### 스칼라 식
- 숫자, 문자, 날짜, case, 엔티티 타입 같은 기본적인 값
- 날짜 함수
   - CURRENT_DATE: 현재 날짜
   - CURRENT_TIME: 현재 시간
   - CURRENT_TIMESTAMP: 현재 날짜 시간
#### CASE 식
- 특정 조건에 따라 분기할 때 CASE식 사용
- 4가지 CASE 식
   - 기본 CASE
   - 심플 CASE
   - COALESCE
   - NULLIF
~~~ java
// 기본 CASE
SELECT
    CASE WHEN m.age <= 10 THEN '학생요금'
         WHEN m.age >= 60 THEN '경로요금'
         ELSE '일반요금'
    END
FROM Member m

// 심플 CASE
// 자바의 switch case문과 비슷
SELECT
    CASE t.name
        WHEN '팀A' THEN '인센티브 110%'
        WHEN '팀B' THEN '인센티브 120%'
        ELSE '인센티브 105%'
    END
FROM Team t

// COALESCE
// 스칼라 식을 차례대로 조회해서 null이 아니면 반환
// m.username이 null이면 '이름없는 회원'을 반환
SELECT COALESCE(m.username, '이름없는 회원') FROM Member M

// NULLIF
// 두 값이 같으면 null 반환, 다르면 첫번째 값
// 보통 집합 함수에 사용
SELECT NULLIF(m.username, '관리자') FROM Member m
~~~
- 기타 정리
   - enum은 == 비교 연산만 지원
   - 임베디드 타입은 비교를 지원하지 않음

#### Named 쿼리
- 어플리케이션 로딩 시점에 JPQL 문법을 체크하고 미리 파싱해줌
- 오류를 빨리 확인할 수 있고, 사용하는 시점에는 파싱된 결과를 재사용
- 성능상 이점
- @NamedQuery 어노테이션이나 XML에 작성 가능
##### Named 쿼리를 어노테이션에 정의
- 정의
~~~ java
@Entity
@NamedQuery(
    name = "Member.findByUsername",
    query = "SELECT m FROM Member m WHERE m.username = :username"
)
public class Member {
    ...
}
~~~
- 사용
~~~ java
List<Member> resultList = em.createNamedQuery("Member.findByUsername", Member.class)
                                  .setParameter("username", "회원1")
                                  .getResultList();
~~~
##### 2개 이상 정의
- @NamedQueries 어노테이션 사용
~~~ java
@Entity
@NamedQueries({
    @NamedQuery(
        name = "Member.findByUsername",
        query = "SELECT m FROM Member m WHERE m.username = :username"
    ), 
    @NamedQuery(
        name = "Member.count",
        query = "SELECT COUNT(m) FROM Member m"
    )
})
Public class Member { ... }
~~~