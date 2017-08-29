### 스프링 데이터 JPA?
> 스프링 데이터 프로젝트 중에 하나.<br>
데이터 접근 계층을 개발할 때 구현 클래스 없이 인터페이스만 작성해도 개발을 완료할 수 있다. 생산성 향상!
 
### 1. 스프링 데이터 JPA 설정

###  ■ Maven dependency
```
<!-- jpa -->
<dependency>
	<groupId>org.hibernate</groupId>
	<artifactId>hibernate-core</artifactId>
	<version>5.2.10.Final</version>
</dependency>
<dependency>
	<groupId>org.springframework.data</groupId>
	<artifactId>spring-data-jpa</artifactId>
	<version>1.11.6.RELEASE</version>
</dependency>
```

### ■ 환경설정

###  - Java Config 방식
```java
@Configuration
@EnableJpaRepositories(basepackages = "jpabook.jpashop.repository")
public class AppConfig {}
```

###  - XML 방식
```java
//appConfig.xml
<jpa:repositories base-package="jpabook.jpashop.repository" />
```

### - 적용 예시
```java
@Configuration
@PropertySource("classpath:/application.properties")
@EnableTransactionManagement
@EnableJpaRepositories(basePackages = "com.yg.reservation.repository", 
	entityManagerFactoryRef = "entityManagerFactory")
public class DbConfig {
	@Value("${spring.datasource.driver-class-name}")
	private String driverClassName;
	@Value("${spring.datasource.url}")
	private String url;
	@Value("${spring.datasource.username}")
	private String username;
	@Value("${spring.datasource.password}")
	private String password;

	@Bean
	public DataSource dataSource() {
		BasicDataSource dataSource = new BasicDataSource();
		dataSource.setDriverClassName(driverClassName);
		dataSource.setUrl(url);
		dataSource.setUsername(username);
		dataSource.setPassword(password);
		return dataSource;
	}

	@Bean
	public LocalContainerEntityManagerFactoryBean entityManagerFactory() {
		LocalContainerEntityManagerFactoryBean emf = new LocalContainerEntityManagerFactoryBean();
		emf.setDataSource(dataSource());
		emf.setPackagesToScan("com.yg.reservation.domain");

		HibernateJpaVendorAdapter jpaVendorAdapterendorAdapter = new HibernateJpaVendorAdapter();
		jpaVendorAdapterendorAdapter.setShowSql(true);
		emf.setJpaVendorAdapter(jpaVendorAdapterendorAdapter);
		emf.setJpaProperties(additionalProperties());

		return emf;
	}

	Properties additionalProperties() {
		Properties properties = new Properties();
		properties.setProperty("hibernate.dialect",
				"org.hibernate.dialect.MySQL5Dialect");
		return properties;
	}

	@Bean
	public PlatformTransactionManager transactionManager(
			EntityManagerFactory emf) {
		JpaTransactionManager transactionManager = new JpaTransactionManager();
		transactionManager.setEntityManagerFactory(emf);

		return transactionManager;
	}

}

```


### 2. 공통 인터페이스 기능

```java
// JpaRepository 공통 기능 인터페이스
@NoRepositoryBean
public interface JpaRepository<T, ID extends Serializable>
		extends PagingAndSortingRepository<T, ID>, QueryByExampleExecutor<T> {

	/*
	 * (non-Javadoc)
	 * @see org.springframework.data.repository.CrudRepository#findAll()
	 */
	List<T> findAll();

	...
}

// JpaRepository를 사용하는 인터페이스
public interface ReviewRepository extends JpaRepository<Review, Integer> {
	public List<Review> findByProductId(int productId, Pageable pageable); // 추가 메소드

}

```

### ■ 주요 메소드

| 메소드         | 설명                                       |
| ----------- | ---------------------------------------- |
| save(S)     | 새로운 엔티티를 저장하고, 이미 있는 엔티티는 수정             |
| delete(T)   | 엔티티 하나를 삭제. 내부에서 EntityManager.remove() 호출 |
| findOne(ID) | 엔티티 하나를 조회. 내부에서 EntityManager.find() 호출 |
| getOne(ID)  | 엔티티를 프록시에서 조회. 내부에서 EntityManager.getReference() 호출 |
| findAll     | 모든 엔티티 조회. 정렬이나 페이징 조건 파라미터를 제공할 수 있다.   |


### 3. 쿼리 메소드 기능

**스프링 데이터 JPA의 마법같은 기능.**
**메소드 이름 만으로 쿼리를 생성하는 기능이 있다.**

> 인터페이스 메소드만 선언하면 메소드 이름으로 JPQL 쿼리를 생성해서 실행.

**스프링 데이터 JPA가 제공하는 쿼리 메소드 기능 3가지**
- 메소드 이름으로 쿼리 생성
- 메소드 이름으로 JPA NamedQuery 호출
- @Query 어노테이션을 사용해서 Repository 인터페이스에 쿼리 직접 정의

### 3-1. 메소드 이름으로 쿼리 생성(Query Creation)

```java
public interface UserRepository extends Repository<User, Long> {

  List<User> findByEmailAddressAndLastname(String emailAddress, String lastname);
}
```
스프링 데이터 JPA가 메소드를 분석하여 JPQ를 생성하고 실행한다.

```
select u from User u where u.emailAddress = ?1 and u.lastname = ?2
```



**Table. 메소드 이름으로 지원되는 키워드**

| Keyword             | Sample                                | JPQL snippet                             |
| ------------------- | ------------------------------------- | ---------------------------------------- |
| `And`               | `findByLastnameAndFirstname`          | `… where x.lastname = ?1 and x.firstname = ?2` |
| `Or`                | `findByLastnameOrFirstname`           | `… where x.lastname = ?1 or x.firstname = ?2` |
| `Between`           | `findByStartDateBetween`              | `… where x.startDate between 1? and ?2`  |
| `LessThan`          | `findByAgeLessThan`                   | `… where x.age < ?1`                     |
| `GreaterThan`       | `findByAgeGreaterThan`                | `… where x.age > ?1`                     |
| `After`             | `findByStartDateAfter`                | `… where x.startDate > ?1`               |
| `Before`            | `findByStartDateBefore`               | `… where x.startDate < ?1`               |
| `IsNull`            | `findByAgeIsNull`                     | `… where x.age is null`                  |
| `IsNotNull,NotNull` | `findByAge(Is)NotNull`                | `… where x.age not null`                 |
| `Like`              | `findByFirstnameLike`                 | `… where x.firstname like ?1`            |
| `NotLike`           | `findByFirstnameNotLike`              | `… where x.firstname not like ?1`        |
| `StartingWith`      | `findByFirstnameStartingWith`         | `… where x.firstname like ?1` (parameter bound with appended `%`) |
| `EndingWith`        | `findByFirstnameEndingWith`           | `… where x.firstname like ?1` (parameter bound with prepended `%`) |
| `Containing`        | `findByFirstnameContaining`           | `… where x.firstname like ?1` (parameter bound wrapped in `%`) |
| `OrderBy`           | `findByAgeOrderByLastnameDesc`        | `… where x.age = ?1 order by x.lastname desc` |
| `Not`               | `findByLastnameNot`                   | `… where x.lastname <> ?1`               |
| `In`                | `findByAgeIn(Collection<Age> ages)`   | `… where x.age in ?1`                    |
| `NotIn`             | `findByAgeNotIn(Collection<Age> age)` | `… where x.age not in ?1`                |
| `True`              | `findByActiveTrue()`                  | `… where x.active = true`                |
| `False`             | `findByActiveFalse()`                 | `… where x.active = false`               |



### 3-2. 메소드 이름으로 JPA NamedQueries 사용하기

> 설정하는 방법에는 XML에 선언 또는 어노테이션 사용의 두 가지가 있다. 

#### XML named query 정의

> `<named-query />`  엘리먼트를   `META-INF`  경로에 위치한 `orm.xml` JPA 설정 파일에  추가하여 사용.

**Example. XML named query 설정**

```
<named-query name="User.findByLastname">
  <query>select u from User u where u.lastname = ?1</query>
</named-query>
```



#### 어노테이션 설정

어노테이션 설정 방식은 다른 설정 파일을 편집할 필요가 없어, 더 적은 유지비용이 장점이다.

**Example. named query 설정에 기반한 어노테이션**

```
@Entity
@NamedQuery(name = "User.findByEmailAddress",
  query = "select u from User u where u.emailAddress = ?1")
public class User {

}
```



#### 인터페이스 선언하기

위의 Named query들을 실행하게 하려면, 아래 예처럼 인터페이스에 관련 메소드를 작성하면 된다.

**Example. UserRepository에 쿼리 메소드 선언**

```
public interface UserRepository extends JpaRepository<User, Long> {

  List<User> findByLastname(String lastname);

  User findByEmailAddress(String emailAddress);
}
```



### 3-3. @Query 

쿼리 어노테이션을 사용하여, 쿼리 메소드에 쿼리를 선언해 줄 수 있다. 제공되는 메소드 이름으로 구현하기 어려운 복잡한 쿼리에 사용.

**Example. Declare query at the query method using @Query**

```
public interface UserRepository extends JpaRepository<User, Long> {

  @Query("select u from User u where u.emailAddress = ?1")
  User findByEmailAddress(String emailAddress);
}
```

>  더 많은 사용 예제 링크:  https://docs.spring.io/spring-data/jpa/docs/1.3.0.RELEASE/reference/html/jpa.repositories.html

반환 타입
12.4 쿼리 메소드 기능
190
한 건 이상 : 컬렉션 인터페이스 사용
단 건 : 반환 타입을 지정
//컬렉션
List<Member> findByName(String name);
//단건, 내부 Query.getSingleResult() 호출
//스프링 데이터 JPA는 단건 조회시 예외가 발생하면 무시하고 null 반환
Member findByEmail(String email);
조회 결과가 없는 경우
컬렉션 : 빈 컬렉션
단건 : null
페이징과 정렬
쿼리 메소드는 페이징과 정렬 기능을 사용하도록 2가지 파라미터 제공
org.springframework.data.domain.Sort : 정렬기능
org.springframework.data.domain.Pageable : 페이징 기능(내부에 Sort 포함)
페이징과 정렬 사용 예제
// count 쿼리
Page<Member> findByName(String name, Pageable pageable);
//count 쿼리 사용 안 함
List<Member> findByName(String name, Pageable pageable);
List<Member> findByName(String name, Sort sort);
페이지 실행 코드
12.4 쿼리 메소드 기능
191
//페이징 조건과 정렬 조건 설정
PageRequest pageRequest =
new PageRequest(0, 10, new Sort(Direction.DESC, "name));
Page<Member> result =
memberRepository.findByNameStartingWith("김", pageRequest);
List<Member> members = result.getContent(); //조회된 데이터
int totalPage = result.getTotalPages(); //전체 페이지 수
boolean hasNextPage = result.hasNextPage(); //다음 페이지 존재
여부
Pageable과 Page를 사용하면 지루하고 반복적인 페이지 처리를 손쉽게 개발
스프링 MVC에서
스프링 MVC에서 편리하게 사용하도록 HandlerMethodArgumentResolver 제공
@RequestMapping(value = "/members", method = RequestMethod.GET)
public String list(Pageable pageable, Model model) {
Page<Member> page = memberService.findMembers(pageable);
model.addAttribute("members", page.getContent());
return "members/memberList";
}
기본값 : page = 0, size = 20
- page : 현재 페이지, 0부터 시작
- size : 한 페이지에 노출할 데이터 건 수
- sort : 정렬 조건 정의
```
12.4 쿼리 메소드 기능
