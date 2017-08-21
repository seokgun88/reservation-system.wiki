### [설정 관련한 상세 정보](https://medium.com/@oopchoi/jpa-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D-fc443b647ec8)

## 1. JPA 구현체인 하이버네이트 라이브러리
라이브러리 | 설명
--- | ---
hibernate-core | 하이버네이트 라이브러리
hibernate-entity-manager | 하이버네이트가 JPA 구현체로 동작하도록 JPA 표준을 구현한 라이브러리_(deprecated)_
hibernate-jpa-2.1-api |  JPA 2.1 표준 API를 모아둔 라이브러리

> hibernate-entity-manager가 deprecated 되었다. 대신에 hibernate-core를 사용하라고 한다.(2017-08-22)

## 2. persistence.xml 설정
- JPA는 persistence.xml을 사용해서 필요한 설정 정보를 관리한다.
- META-INF/persistence.xml가 클래스 패스에 경로에 있으면 별도의 설정없이 JPA를 인식한다.

> [persistence.xml 설정 예시](https://dzone.com/articles/jpa-tutorial-setting)

### ■ persistence-unit
- 일반적으로 연결할 데이타베이스 하나당 영속성 유닛을 등록한다.
- 고유한 이름을 부여하자.
```
<persistence-unit name="yg_reservation">
```

### ■ JPA 표준 속성
   - javax.persistence.jdbc.driver : JDBC 드라이버
   - javax.persistence.jdbc.user : 데이터베이스 접속 아이디
   - javax.persistence.jdbc.password : 데이터베이스 접속 비밀번호
   - javax.persistence.jdbc.url : 데이터베이스 접속 URL

### ■ 하이버네이트 설정
   - hibernate.dialect : 데이터베이스 방언 설정

```
<property name="hibernate.dialect" value="org.hibernate.dialect.MySQL5Dialect" />
```
> [DB 종류에 따른 Dialect Value](https://docs.jboss.org/jbossas/docs/Server_Configuration_Guide/beta500/html/ch13s07.html)

### ■ 데이터베이스 방언
- JPA는 특정 데이터베이스에 종속적이지 않은 기술.
- 다른 데이터베이스로 손쉽게 교체할 수 있다.
- SQL 표준을 지키지 않거나 특정 데이터베이스만의 고유한 기능을 JPA에서는 "Dialect(방언)"이라고 한다.

출처 및 참조: https://ultrakain.gitbooks.io/jpa/content/chapter2/chapter2.html