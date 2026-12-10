# Testing Patterns Reference (Java)

Quick reference of Java testing patterns — JUnit 5 (Jupiter), Mockito, AssertJ, Spring MockMvc, and Testcontainers — illustrating the universal principles from the `test-driven-development-java` skill. The principles (Arrange-Act-Assert, naming, mock discipline, anti-patterns) apply in any ecosystem; the syntax and tooling shown here are Java-specific. In another stack, follow the same principles with the repository's own test framework and commands.

## Table of Contents

- [Test Structure (Arrange-Act-Assert)](#test-structure-arrange-act-assert)
- [Test Naming Conventions](#test-naming-conventions)
- [Common Assertions (AssertJ)](#common-assertions-assertj)
- [Mocking Patterns (Mockito)](#mocking-patterns-mockito)
- [Parameterized Tests](#parameterized-tests)
- [Repository / Persistence Testing](#repository--persistence-testing)
- [Web Layer Testing (MockMvc)](#web-layer-testing-mockmvc)
- [Full Integration Testing (Testcontainers)](#full-integration-testing-testcontainers)
- [E2E Testing (Selenium / Playwright for Java)](#e2e-testing-selenium--playwright-for-java)
- [Test Anti-Patterns](#test-anti-patterns)

## Test Structure (Arrange-Act-Assert)

```java
@Test
void describesExpectedBehavior() {
    // Arrange: Set up test data and preconditions
    CreateTaskRequest input = new CreateTaskRequest("Test Task", Priority.HIGH);

    // Act: Perform the action being tested
    Task result = taskService.createTask(input);

    // Assert: Verify the outcome
    assertThat(result.getTitle()).isEqualTo("Test Task");
    assertThat(result.getPriority()).isEqualTo(Priority.HIGH);
    assertThat(result.getStatus()).isEqualTo(TaskStatus.PENDING);
}
```

## Test Naming Conventions

```java
// Pattern: method name reads as [unit] [expected behavior] [condition]
@Nested
class CreateTask {
    @Test void createsATaskWithDefaultPendingStatus() {}
    @Test void throwsValidationExceptionWhenTitleIsEmpty() {}
    @Test void trimsWhitespaceFromTitle() {}
    @Test void generatesAUniqueIdForEachTask() {}
}
```

`@Nested` classes (JUnit 5) group tests by the method or scenario under test, similar to `describe` blocks in other frameworks. `@DisplayName` can add a human-readable sentence for test reports without changing the method name.

## Common Assertions (AssertJ)

```java
import static org.assertj.core.api.Assertions.*;

// Equality
assertThat(result).isEqualTo(expected);          // equals()
assertThat(result).isSameAs(expected);           // reference equality
assertThat(result).usingRecursiveComparison().isEqualTo(expected); // deep equality

// Truthiness / nullness
assertThat(result).isTrue();
assertThat(result).isFalse();
assertThat(result).isNull();
assertThat(result).isNotNull();

// Numbers
assertThat(result).isGreaterThan(5);
assertThat(result).isLessThanOrEqualTo(10);
assertThat(result).isCloseTo(0.3, within(0.00001)); // floating point

// Strings
assertThat(result).matches("pattern.*");
assertThat(result).contains("substring");

// Collections / Objects
assertThat(list).contains(item);
assertThat(list).hasSize(3);
assertThat(object).hasFieldOrPropertyWithValue("status", TaskStatus.PENDING);
assertThat(list).extracting(Task::getTitle).containsExactly("A", "B", "C");

// Exceptions
assertThatThrownBy(() -> service.doThing())
    .isInstanceOf(ValidationException.class)
    .hasMessage("specific message");

assertThatExceptionOfType(ValidationException.class)
    .isThrownBy(() -> service.doThing());

// Async (CompletableFuture)
assertThat(asyncFuture.get(1, TimeUnit.SECONDS)).isEqualTo(expectedValue);

// Optional
assertThat(result).isPresent().contains(expectedValue);
assertThat(result).isEmpty();
```

## Mocking Patterns (Mockito)

### Mock Objects and Stubbing

```java
@ExtendWith(MockitoExtension.class)
class TaskServiceTest {

    @Mock
    private TaskRepository repository;

    @InjectMocks
    private TaskService taskService;

    @Test
    void returnsTaskWhenFound() {
        Task task = new Task("1", "Test", TaskStatus.PENDING, Instant.now());
        when(repository.findById("1")).thenReturn(Optional.of(task));

        Task result = taskService.getTask("1");

        assertThat(result.getTitle()).isEqualTo("Test");
    }

    @Test
    void savesTaskExactlyOnce() {
        taskService.createTask(new CreateTaskRequest("Test"));

        verify(repository, times(1)).save(any(Task.class));
    }
}
```

### Argument Captors

```java
@Test
void savesTaskWithTrimmedTitle() {
    ArgumentCaptor<Task> captor = ArgumentCaptor.forClass(Task.class);

    taskService.createTask(new CreateTaskRequest("  Buy groceries  "));

    verify(repository).save(captor.capture());
    assertThat(captor.getValue().getTitle()).isEqualTo("Buy groceries");
}
```

### Mock at Boundaries Only

```
Mock these:                    Don't mock these:
├── Repository/DAO calls       ├── Internal utility/helper methods
├── HTTP clients (RestTemplate, ├── Business logic in the class under test
│   WebClient, Feign)          ├── Data transformations / mappers
├── File system operations     ├── Validation functions
├── External API clients       ├── Value objects, records
└── Clock/time (inject Clock)  └── Pure functions
```

### Injecting a Clock Instead of Mocking `Instant.now()`

```java
// Production code depends on java.time.Clock, not Instant.now() directly
public class TaskService {
    private final Clock clock;

    public Task completeTask(String id) {
        Task task = repository.findById(id).orElseThrow();
        task.setCompletedAt(Instant.now(clock)); // deterministic in tests
        return repository.save(task);
    }
}

// Test supplies a fixed clock — no mocking needed
Clock fixedClock = Clock.fixed(Instant.parse("2025-01-01T00:00:00Z"), ZoneOffset.UTC);
TaskService service = new TaskService(repository, fixedClock);
```

## Parameterized Tests

```java
@ParameterizedTest
@ValueSource(strings = {"", "   ", "\t"})
void rejectsBlankTitles(String blankTitle) {
    assertThatThrownBy(() -> taskService.createTask(new CreateTaskRequest(blankTitle)))
        .isInstanceOf(ValidationException.class);
}

@ParameterizedTest
@CsvSource({
    "PENDING, false",
    "IN_PROGRESS, false",
    "COMPLETED, true"
})
void isDoneReflectsStatus(TaskStatus status, boolean expectedIsDone) {
    Task task = TaskTestData.aTask().withStatus(status).build();

    assertThat(task.isDone()).isEqualTo(expectedIsDone);
}
```

## Repository / Persistence Testing

```java
@DataJpaTest
class TaskRepositoryTest {

    @Autowired
    private TaskRepository repository;

    @Autowired
    private TestEntityManager entityManager;

    @Test
    void findsTasksByStatusOrderedByCreatedAtDescending() {
        entityManager.persist(aTaskEntity("Older", TaskStatus.PENDING, Instant.parse("2025-01-01T00:00:00Z")));
        entityManager.persist(aTaskEntity("Newer", TaskStatus.PENDING, Instant.parse("2025-01-02T00:00:00Z")));
        entityManager.flush();

        List<TaskEntity> result = repository.findByStatusOrderByCreatedAtDesc(TaskStatus.PENDING);

        assertThat(result).extracting(TaskEntity::getTitle).containsExactly("Newer", "Older");
    }
}
```

`@DataJpaTest` rolls back the transaction after each test by default — no manual cleanup needed. Point it at a real database engine with Testcontainers (see below) rather than an in-memory H2 substitute when the production database has engine-specific behavior (JSON columns, window functions, case sensitivity) that H2 doesn't faithfully emulate.

## Web Layer Testing (MockMvc)

```java
@WebMvcTest(TaskController.class)
class TaskControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private TaskService taskService;

    @Test
    void createsTaskAndReturns201() throws Exception {
        Task created = new Task("abc123", "Test Task", TaskStatus.PENDING, Instant.now());
        given(taskService.createTask(any())).willReturn(created);

        mockMvc.perform(post("/api/tasks")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {"title": "Test Task"}
                    """))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.id").value("abc123"))
            .andExpect(jsonPath("$.title").value("Test Task"))
            .andExpect(jsonPath("$.status").value("PENDING"));
    }

    @Test
    void returns422ForInvalidInput() throws Exception {
        mockMvc.perform(post("/api/tasks")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {"title": ""}
                    """))
            .andExpect(status().isUnprocessableEntity())
            .andExpect(jsonPath("$.error.code").value("VALIDATION_ERROR"));
    }

    @Test
    void returns401WithoutAuthentication() throws Exception {
        mockMvc.perform(post("/api/tasks")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {"title": "Test"}
                    """))
            .andExpect(status().isUnauthorized());
    }
}
```

## Full Integration Testing (Testcontainers)

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
class TaskApiIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @DynamicPropertySource
    static void registerDataSource(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void createsAndRetrievesATaskThroughTheRealStack() {
        ResponseEntity<Task> createResponse = restTemplate.postForEntity(
            "/api/tasks", new CreateTaskRequest("Buy groceries"), Task.class);

        assertThat(createResponse.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        String id = createResponse.getBody().getId();

        ResponseEntity<Task> getResponse = restTemplate.getForEntity("/api/tasks/" + id, Task.class);
        assertThat(getResponse.getBody().getTitle()).isEqualTo("Buy groceries");
    }
}
```

A real Postgres in a disposable container catches schema mismatches, constraint violations, and query bugs that a mocked repository or an H2 in-memory substitute would miss.

## E2E Testing (Selenium / Playwright for Java)

```java
// Playwright for Java
@Test
void userCanCreateAndCompleteATask() {
    try (Playwright playwright = Playwright.create()) {
        Browser browser = playwright.chromium().launch();
        Page page = browser.newPage();

        page.navigate("http://localhost:8080");
        page.getByRole(AriaRole.TEXTBOX, new Page.GetByRoleOptions().setName("Email")).fill("test@example.com");
        page.getByLabel("Password").fill("testpass123");
        page.getByRole(AriaRole.BUTTON, new Page.GetByRoleOptions().setName("Log in")).click();

        page.getByRole(AriaRole.BUTTON, new Page.GetByRoleOptions().setName("New task")).click();
        page.getByRole(AriaRole.TEXTBOX, new Page.GetByRoleOptions().setName("Title")).fill("Buy groceries");
        page.getByRole(AriaRole.BUTTON, new Page.GetByRoleOptions().setName("Create")).click();

        Locator task = page.getByRole(AriaRole.LISTITEM).filter(
            new Locator.FilterOptions().setHasText("Buy groceries"));
        assertThat(task).isVisible();

        task.getByRole(AriaRole.CHECKBOX).check();
        assertThat(task).hasCSS("text-decoration-line", "line-through");

        browser.close();
    }
}
```

Keep E2E tests to the handful of critical user journeys — they're the slowest, most brittle layer and should be a thin cap on the pyramid, not the bulk of the suite.

## Test Anti-Patterns

| Anti-Pattern | Problem | Better Approach |
|---|---|---|
| Testing implementation details | Breaks on refactor | Test inputs/outputs |
| `@SpringBootTest` for every test | Slow suite, long feedback loop | Plain JUnit + Mockito for unit tests; reserve full context loads for real integration tests |
| Shared mutable static state between tests | Tests pollute each other, order-dependent failures | Fresh fixtures per test, `@DirtiesContext` only as a last resort |
| Testing third-party/framework code | Wastes time, not your bug | Mock or stub the boundary, test your own logic |
| `@Disabled`/`@Ignore` to make CI pass | Hides real bugs | Fix or delete the test |
| Overly broad assertions (`assertThat(result).isNotNull()` only) | Doesn't catch regressions | Assert on specific field values |
| Swallowed exceptions in async tests | False passes | Use `assertThatThrownBy`, `CompletableFuture.join()`/`.get()` with a timeout, or AssertJ's async assertions |
| In-memory H2 standing in for production Postgres/MySQL | Misses engine-specific bugs | Use Testcontainers with the real database engine for persistence tests that matter |
