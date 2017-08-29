

- 지루하게 반복되는 CRUD 문제를 세련된 방법으로 해결

- 개발자는 인터페이스만 작성

- Spring Data JPA가 구현 객체를 동적으로 생성해서 주입


> 스프링 프레임워크에서 JPA를 편리하게 사용할 수 있도록 지원하는 프로젝트.

> 스프링 데이터 프로젝트 중에 하나.
> 데이터 접근 계층을 개발할 때 구현 클래스 없이 인터페이스만 작성해도 개발을 완료할 수 있다.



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

메소드 | 설명 
--- | --- 
save(S) | 새로운 엔티티를 저장하고, 이미 있는 엔티티는 수정 
delete(T) | 엔티티 하나를 삭제. 내부에서 EntityManager.remove() 호출 
findOne(ID) | 엔티티 하나를 조회. 내부에서 EntityManager.find() 호출 
getOne(ID) | 엔티티를 프록시에서 조회. 내부에서 EntityManager.getReference() 호출 
findAll | 모든 엔티티 조회. 정렬이나 페이징 조건 파라미터를 제공할 수 있다. 


### 3. 쿼리 메소드 기능

**스프링 데이터 JPA의 마법같은 기능.
메소드 이름 만으로 쿼리를 생성하는 기능이 있다.**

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

### 3-2. 메소드 이름으로 JPA NamedQueries 사용하기
