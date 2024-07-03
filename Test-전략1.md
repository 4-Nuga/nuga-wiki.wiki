## 1. 단위테스트(Unit Test)

- 서비스 내부의 각 함수, 메서드 테스트
- 서비스 내부의 각 부분이 정확하게 작동하는지 확인
- **Fast, Independent, Repeatable ,Self-validating, Thorough** 이 5가지가 **단위 테스팅 principle**

### 1-1 Controller 단위 테스트

- **`@WebMvcTest`** 어노테이션 사용
    - Mvc를 위한 테스트로서 컨트롤러가 설계대로 동작하는지에 대해 검증하는데 필요한 어노테이션
    - 웹 계층에 관련된 빈들만 로드하기 때문에 테스트 실행 시간이 짧음
    - **`@Service, @Component, @Repository`** 등은 사용할 수 없기 때문에 **`@MockBean`**을 사용
- **`@MockBean`** 어노테이션 사용
    - **`@MockBean`** 어노테이션을 사용하면 서비스 레이어를 모킹(가짜 객체를 만든다는 소리)

### 1-2 Service 단위 테스트

- **`@ExtendWith(MockitoExtension.class)`** 어노테이션 사용
    - **JUnit5**의 기능인 **Extension Model**을 활용하여 **Mockito**를 **JUnit5**와 통합하는 역할
    - **`@Mock**, **@InjectMocks**, **@Spy**` 등의 **Mockito** 어노테이션을 **JUnit5** 테스트에서 사용 가능
    - **`@Mock`** 어노테이션은 원본 객체와 같은 메소드를 가지지만 프로그래머가 정의한 대로 동작하도록 설계
    - **`@InjectMocks`** 어노테이션은 생성된 **Mock** 객체를 해당 어노테이션이 붙은 필드(주로 테스트하려는 클래스의 인스턴스)의 필드에 자동으로 주입

### 1-3 Repository 단위 테스트

- **`@DataJpaTest`** 어노테이션 사용
    - **JPA**에 관련된 요소들만 테스트하기 위한 어노테이션으로 **JPA** 테스트에 관련된 설정들만 적용
    - 메모리상에 내부 데이터베이스를 생성하고 **`@Entity`** 클래스들을 등록하고 **JPA Repository** 설정
    - 각 테스트마다 테스트가 완료되면 관련한 설정들은 롤백

### 1-4 Domain 단위 테스트

- **`@Test`** 어노테이션 사용