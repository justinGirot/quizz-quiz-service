# Quiz Service

**Port:** 8084
**Database:** PostgreSQL - `quizzes_db`

## Purpose

The Quiz Service manages all quiz-related operations in the Quiz Play System. It provides functionality for:

- **Quiz Management**: Create, update, publish, and archive quizzes
- **Question Association**: Add and remove questions from quizzes
- **Quiz Discovery**: Browse and search for quizzes by various criteria
- **Access Control**: Support for public and private quizzes with group-based permissions
- **Quiz Validation**: Ensure quiz integrity and question availability

## Scope

### Core Responsibilities

1. **Quiz CRUD Operations**
   - Create draft quizzes
   - Update quiz details (DRAFT only)
   - Add/remove questions from quizzes
   - Publish quizzes (makes them immutable)
   - Archive quizzes (remove from active play)

2. **Quiz Configuration**
   - Set time limits
   - Configure passing scores
   - Enable question/answer randomization
   - Set difficulty levels
   - Associate with groups

3. **Quiz Discovery**
   - List public quizzes
   - Browse quizzes by category
   - Search quizzes by title/description
   - Get popular quizzes (most played)
   - List user's created quizzes
   - List group quizzes

4. **Authorization**
   - Validate user permissions for quiz access
   - Check group membership for private quizzes
   - Verify question access rights
   - Enforce visibility rules

### Business Rules

- **Quiz Creation**: Any authenticated user can create quizzes
- **Question Selection**:
  - Can use any public question (status = VALIDATED)
  - Can use group questions if user is member and visibility allows
- **Quiz Types**:
  - **Public Quiz** (groupId=null): Anyone can play
  - **Group Quiz + PUBLIC visibility**: Anyone can play
  - **Group Quiz + PRIVATE visibility**: Only group members
- **Editing Rules**:
  - DRAFT quizzes: Fully editable by creator
  - PUBLISHED quizzes: Immutable (create new version if changes needed)
  - Creator or admin can archive
- **Publishing Requirements**:
  - Must have at least 1 question
  - All questions must be VALIDATED
  - Questions must be accessible based on permissions
- **Deletion Rules**:
  - Only DRAFT quizzes can be deleted
  - Creator or admin can delete

## Database Schema

### Tables

#### `quizzes`
```sql
CREATE TABLE quizzes (
    id                      BIGSERIAL PRIMARY KEY,
    title                   VARCHAR(200) NOT NULL,
    description             TEXT,
    created_by              BIGINT NOT NULL,
    group_id                BIGINT,                          -- NULL = public quiz
    visibility              VARCHAR(20) NOT NULL,            -- PUBLIC, PRIVATE
    difficulty              VARCHAR(20) NOT NULL,            -- MIXED, EASY, MEDIUM, HARD, EXPERT
    question_count          INTEGER DEFAULT 0,
    time_limit              INTEGER,                         -- Seconds, NULL = no limit
    passing_score           INTEGER,                         -- NULL = no passing requirement
    randomize_questions     BOOLEAN DEFAULT FALSE,
    randomize_answers       BOOLEAN DEFAULT FALSE,
    status                  VARCHAR(20) NOT NULL,            -- DRAFT, PUBLISHED, ARCHIVED
    times_played            INTEGER DEFAULT 0,
    average_score           DECIMAL(5,2),
    created_at              TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at              TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    published_at            TIMESTAMP,

    CHECK (visibility IN ('PUBLIC', 'PRIVATE')),
    CHECK (difficulty IN ('MIXED', 'EASY', 'MEDIUM', 'HARD', 'EXPERT')),
    CHECK (status IN ('DRAFT', 'PUBLISHED', 'ARCHIVED')),
    CHECK (question_count >= 0),
    CHECK (time_limit IS NULL OR time_limit > 0),
    CHECK (passing_score IS NULL OR (passing_score >= 0 AND passing_score <= 100))
);

CREATE INDEX idx_quizzes_group ON quizzes(group_id, visibility, status);
CREATE INDEX idx_quizzes_created_by ON quizzes(created_by, status);
CREATE INDEX idx_quizzes_status ON quizzes(status, visibility);
CREATE INDEX idx_quizzes_popular ON quizzes(times_played DESC, status);
```

#### `quiz_questions`
```sql
CREATE TABLE quiz_questions (
    id                      BIGSERIAL PRIMARY KEY,
    quiz_id                 BIGINT NOT NULL REFERENCES quizzes(id) ON DELETE CASCADE,
    question_id             BIGINT NOT NULL,                 -- Reference to Question Service
    display_order           INTEGER NOT NULL,
    points                  INTEGER,                         -- Override question points (optional)
    created_at              TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    UNIQUE(quiz_id, question_id),
    UNIQUE(quiz_id, display_order),
    CHECK (points IS NULL OR points > 0)
);

CREATE INDEX idx_quiz_questions_quiz ON quiz_questions(quiz_id, display_order);
CREATE INDEX idx_quiz_questions_question ON quiz_questions(question_id);
```

### Entity Relationships

```
┌─────────────────┐
│    Quizzes      │
│                 │
│  + groupId      │
│  + visibility   │
│  + status       │
└────────┬────────┘
         │
         │ 1:N
         ▼
┌─────────────────┐
│ QuizQuestions   │
│                 │
│  + quizId       │
│  + questionId   │ ───────> Question Service
│  + displayOrder │
│  + points       │
└─────────────────┘
```

## API Endpoints

### Quiz Management

```
POST   /api/quizzes
  - Create a new quiz (DRAFT status)
  - Auth: Required
  - Body: { title, description, groupId?, visibility, difficulty, timeLimit?, passingScore?, randomizeQuestions?, randomizeAnswers? }
  - Returns: QuizDTO

PUT    /api/quizzes/{id}
  - Update quiz (DRAFT only)
  - Auth: Creator or Admin
  - Body: Same as create
  - Returns: QuizDTO

DELETE /api/quizzes/{id}
  - Delete quiz (DRAFT only)
  - Auth: Creator or Admin
  - Returns: { message }

PUT    /api/quizzes/{id}/publish
  - Publish quiz (makes it immutable)
  - Auth: Creator or Admin
  - Returns: QuizDTO

PUT    /api/quizzes/{id}/archive
  - Archive quiz (removes from active play)
  - Auth: Creator or Admin
  - Returns: QuizDTO

POST   /api/quizzes/{id}/questions
  - Add question to quiz
  - Auth: Creator or Admin
  - Body: { questionId, displayOrder?, points? }
  - Returns: QuizQuestionDTO

DELETE /api/quizzes/{id}/questions/{questionId}
  - Remove question from quiz
  - Auth: Creator or Admin
  - Returns: { message }

PUT    /api/quizzes/{id}/questions/reorder
  - Reorder questions in quiz
  - Auth: Creator or Admin
  - Body: [ { questionId, displayOrder }, ... ]
  - Returns: List<QuizQuestionDTO>
```

### Quiz Discovery

```
GET    /api/quizzes
  - List public quizzes (paginated)
  - Query params: page, size, sort, search, difficulty, minQuestions, maxQuestions
  - Returns: Page<QuizDTO>

GET    /api/quizzes/{id}
  - Get quiz details
  - Auth: Required (validates access)
  - Returns: QuizDTO with questions

GET    /api/quizzes/group/{groupId}
  - List group quizzes
  - Auth: Required
  - Query params: page, size, sort
  - Returns: Page<QuizDTO>

GET    /api/quizzes/my-quizzes
  - User's created quizzes
  - Auth: Required
  - Query params: page, size, sort, status
  - Returns: Page<QuizDTO>

GET    /api/quizzes/popular
  - Most played quizzes
  - Query params: page, size, period (week, month, all-time)
  - Returns: Page<QuizDTO>

GET    /api/quizzes/categories/{categoryId}
  - Quizzes by category
  - Query params: page, size, sort
  - Returns: Page<QuizDTO>

GET    /api/quizzes/search
  - Search quizzes by title/description
  - Query params: q, page, size
  - Returns: Page<QuizDTO>
```

### Internal/Service-to-Service Endpoints

```
GET    /api/quizzes/{id}/questions
  - Get quiz questions with full details
  - Auth: Service token
  - Returns: List<QuizQuestionDetailDTO>

GET    /api/quizzes/{id}/validate
  - Validate quiz exists and user can play
  - Auth: Service token
  - Params: userId
  - Returns: { canPlay: boolean, reason?: string }

POST   /api/quizzes/{id}/increment-plays
  - Increment times played counter
  - Auth: Service token
  - Returns: { timesPlayed }

POST   /api/quizzes/{id}/update-stats
  - Update average score after quiz completion
  - Auth: Service token
  - Body: { score }
  - Returns: { averageScore }
```

## Data Models

### Enums

```java
enum QuizVisibility {
    PUBLIC,    // Anyone can play
    PRIVATE    // Only group members (if group quiz)
}

enum QuizDifficulty {
    MIXED,     // Mixed difficulty questions
    EASY,      // Easy questions only
    MEDIUM,    // Medium questions only
    HARD,      // Hard questions only
    EXPERT     // Expert questions only
}

enum QuizStatus {
    DRAFT,      // Being created/edited
    PUBLISHED,  // Available to play (immutable)
    ARCHIVED    // No longer available
}
```

### DTOs

```java
QuizDTO {
    Long id;
    String title;
    String description;
    Long createdBy;
    String creatorName;           // Denormalized
    Long groupId;
    String groupName;             // Denormalized (if group quiz)
    QuizVisibility visibility;
    QuizDifficulty difficulty;
    Integer questionCount;
    Integer timeLimit;
    Integer passingScore;
    Boolean randomizeQuestions;
    Boolean randomizeAnswers;
    QuizStatus status;
    Integer timesPlayed;
    Double averageScore;
    LocalDateTime createdAt;
    LocalDateTime updatedAt;
    LocalDateTime publishedAt;
}

QuizQuestionDTO {
    Long id;
    Long quizId;
    Long questionId;
    String questionText;          // Denormalized
    Integer displayOrder;
    Integer points;
    LocalDateTime createdAt;
}

QuizQuestionDetailDTO {
    Long id;
    Long questionId;
    String text;
    QuestionType type;
    String categoryName;
    String difficultyName;
    Integer basePoints;
    Integer overridePoints;
    Integer displayOrder;
    List<AnswerDTO> answers;
}
```

## Technology Stack

- **Java**: 21
- **Spring Boot**: 3.4.0
- **Database**: PostgreSQL 16
- **Migrations**: Liquibase
- **Security**: Spring Security + JWT
- **HTTP Client**: RestTemplate/WebClient for service calls
- **Documentation**: SpringDoc OpenAPI
- **Testing**: JUnit 5, Mockito, AssertJ, WireMock

## Dependencies

Same as Group Service plus:
```xml
<!-- For calling Question Service -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>

<!-- For mocking external services in tests -->
<dependency>
    <groupId>org.wiremock</groupId>
    <artifactId>wiremock-standalone</artifactId>
    <version>3.3.1</version>
    <scope>test</scope>
</dependency>
```

## Configuration

### application.properties

```properties
# Server Configuration
server.port=8084
spring.application.name=quiz-service

# Database Configuration
spring.datasource.url=jdbc:postgresql://localhost:5432/quizzes_db
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.datasource.driver-class-name=org.postgresql.Driver

# JPA Configuration
spring.jpa.hibernate.ddl-auto=none
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

# Liquibase
spring.liquibase.change-log=classpath:db/changelog/db.changelog-master.yaml
spring.liquibase.enabled=true

# JWT Configuration
jwt.secret=${JWT_SECRET}
jwt.expiration=86400000

# Service URLs
question.service.url=${QUESTION_SERVICE_URL:http://localhost:8082}
group.service.url=${GROUP_SERVICE_URL:http://localhost:8083}

# Eureka Client (optional)
eureka.client.enabled=${EUREKA_ENABLED:false}
eureka.client.service-url.defaultZone=http://localhost:8761/eureka/

# Actuator
management.endpoints.web.exposure.include=health,info,metrics
management.endpoint.health.show-details=when-authorized

# OpenAPI
springdoc.api-docs.path=/api-docs
springdoc.swagger-ui.path=/swagger-ui.html
```

## Service Communication

### Calls to Question Service

```java
// Validate question exists and is accessible
GET {question.service.url}/api/questions/{questionId}

// Get questions by IDs
GET {question.service.url}/api/questions?ids={id1},{id2},{id3}

// Check question visibility
GET {question.service.url}/api/questions/{questionId}/validate?userId={userId}
```

### Calls to Group Service

```java
// Check if user is member of group
GET {group.service.url}/api/groups/{groupId}/members/{userId}

// Validate group exists
GET {group.service.url}/api/groups/{groupId}/validate
```

## Scalability Considerations

- **Indexing**: Indexes on groupId, createdBy, status for fast queries
- **Caching**: Cache popular quizzes in Redis (TTL: 1 hour)
- **Denormalization**: Store question count to avoid expensive joins
- **Pagination**: All list endpoints paginated (max 100 items)
- **Async Updates**: Update statistics asynchronously
- **Connection Pooling**: Optimized HikariCP configuration

## Security

- **Authentication**: JWT token validation
- **Authorization**:
  - Creator can edit own quizzes
  - Admin can edit any quiz
  - Visibility checks for quiz access
- **Input Validation**: Bean Validation + custom validators
- **XSS Prevention**: Sanitize title and description
- **Question Validation**: Verify question access before adding to quiz

## Testing Strategy

- **Unit Tests**: Service layer, validators
- **Integration Tests**: Full Spring context with H2
- **API Tests**: MockMvc for controllers
- **Service Tests**: WireMock for Question/Group service calls
- **Target Coverage**: 85-90%

## API Gateway Integration

Routes: `/api/quizzes/**` → `http://quiz-service:8084/api/quizzes/**`

## Future Enhancements

- Quiz templates (reusable structures)
- Quiz tags/categories
- Quiz versions (edit published quiz → create new version)
- Quiz cloning
- Collaborative quiz creation
- Quiz difficulty auto-calculation based on questions
- Quiz recommendations
- Time-based quizzes (available only during certain periods)

---

**Service Owner**: Quiz Play System Team
**Created**: 2024-01-20
**Last Updated**: 2024-01-20
**Version**: 1.0.0
