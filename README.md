# SmartHireIQ

![SmartHireIQ Application](src/smarthireiq.png)

SmartHireIQ is a Java desktop application designed to help businesses assess candidates after the initial CV screening stage.

The application allows employers to use IQ-style assessments that can be matched to business and role requirements, helping provide an additional structured measure when evaluating suitable candidates.

## Business Purpose

SmartHireIQ is designed to support businesses during candidate selection after the initial CV screening stage.

It provides structured IQ-style assessments that can be matched to role and business requirements, helping employers compare candidates using an additional measure beyond CV experience alone.

The aim is to support more consistent, evidence-based hiring decisions by combining candidate screening with assessment results and performance data.

## Main Features

- Candidate IQ-style assessment
- Randomised questions based on difficulty
- Timed assessment workflow
- Automatic score calculation
- Candidate results and personality matching
- Cloud-hosted question and result data
- Leaderboard and ranking system
- Anonymous leaderboard option
- PDF certificate generation
- Application settings and media support

## Technology Stack

- Java
- Java Swing
- Microsoft Azure SQL Database
- JDBC
- SQL
- Apache PDFBox
- IntelliJ IDEA
- Git

## Application Workflow

```text
CV Screening
     |
     v
Candidate Assessment
     |
     v
Questions matched to assessment requirements
     |
     v
Timed IQ Test
     |
     v
Score and Result Calculation
     |
     v
Candidate Results / Leaderboard
     |
     v
PDF Certificate
```

## Software Architecture

The application uses separate Java classes for different responsibilities:

- `SmartHire.java` - main interface and assessment workflow
- `DatabaseConnection.java` - Azure SQL connection and question retrieval
- `DatabaseLeaderboard.java` - result storage and leaderboard queries
- `Questions.java` - assessment question model
- `LeaderboardEntry.java` - leaderboard data model
- `PersonalityMatcher.java` - result matching
- `CertificateGenerator.java` - PDF certificate creation
- `Settings.java` - application settings

## Database Integration

SmartHireIQ connects to a Microsoft Azure SQL Database using JDBC.

The database is used to:

- store assessment questions
- retrieve questions by difficulty
- save candidate results
- rank assessment results
- support leaderboard functionality

Prepared SQL statements are used for database operations.

Connection details are stored securely using environment variables or another configuration method.

Example:

```java
String databaseUrl = System.getenv("SMARTHIRE_DB_URL");
String databaseUser = System.getenv("SMARTHIRE_DB_USER");
String databasePassword = System.getenv("SMARTHIRE_DB_PASSWORD");
```

## Current Engineering Practices

- Unit and integration testing for core application behaviour
- GitHub Actions for automated CI/CD checks
- Maven or Gradle for dependency and build management
- Structured logging and improved exception handling
- Secure cloud configuration for database connectivity
- Separation between UI, business logic, and database access layers

## Disclaimer

SmartHireIQ is a software engineering project. Its IQ-style assessments could be considered professional psychological or clinical assessments.

## Author

**Daniel Virlan**
