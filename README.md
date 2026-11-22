# ORM & Hibernate Fundamentals

A hands-on Java project exploring Object–Relational Mapping (ORM) with **Hibernate ORM 6** and **Jakarta Persistence (JPA)**. The repository contains focused examples that demonstrate how Java entities map to relational database tables, how Hibernate manages persistence, and how to work with relationships, queries, fetching strategies, and transaction-related behavior.

> **Project type:** Learning and demonstration project  
> **Language:** Java 21  
> **Build tool:** Apache Maven  
> **ORM framework:** Hibernate ORM 6.6.15.Final  
> **Database:** MySQL  
> **Persistence API:** Jakarta Persistence

## Overview

The goal of this project is to build a practical understanding of Hibernate and ORM concepts through small, topic-focused examples. Each demo isolates a particular feature so that its behavior can be studied, executed, and compared.

Topics represented in the source include:

- Entity mapping and basic persistence operations (create, read, update, and delete)
- Hibernate session management and persistence-context behavior
- Dirty checking and flushing
- Entity relationships, including one-to-many and many-to-many mappings
- Cascade operations and embedded value types
- Inheritance mapping
- Lazy/eager fetching, fetch joins, and the N+1 select problem
- HQL and JPQL queries, joins, and projections
- Batch inserts
- Optimistic and pessimistic locking
- Hibernate SQL logging and statistics

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java 21 | Application language and runtime |
| Hibernate ORM 6.6.15.Final | ORM implementation |
| Jakarta Persistence | Standard persistence annotations and APIs |
| MySQL Connector/J 9.2.0 | MySQL JDBC connectivity |
| MySQL | Relational database |
| Apache Maven | Dependency and build management |

## Repository Structure

```text
ORM-and-Hiberanae/
├── pom.xml
├── src/
│   └── main/
│       ├── java/
│       │   ├── BatchDemo/          # Batch insert examples
│       │   ├── CascadeDemo/        # Cascade operation examples
│       │   ├── EmbeddedDemo/       # Embeddable types and related queries
│       │   ├── EntityRelationship/ # Entity association mappings
│       │   ├── Fetching/            # Fetch strategies and fetch joins
│       │   ├── HQLDemo/             # Hibernate Query Language examples
│       │   ├── InheritanceDemo/    # Entity inheritance mapping
│       │   ├── JPQLDemo/            # JPQL queries and joins
│       │   ├── LockingDemo/         # Locking and DTO projection examples
│       │   ├── ManyToMany/          # Many-to-many mapping
│       │   ├── NPlusOne/            # N+1 query behavior
│       │   └── org/example/         # Core entities and Hibernate utilities
│       └── resources/
│           └── hibernate.cfg.xml    # Persistence/database configuration
└── README.md
```

The folders are organized as learning demonstrations rather than as one production application. Refer to each package's Java classes to see its specific setup and execution entry point.

## Prerequisites

Before running the examples, install:

- JDK 21
- Apache Maven
- MySQL Server
- An IDE such as IntelliJ IDEA or Eclipse (optional)

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/techpremkumar/ORM-and-Hiberanae.git
cd ORM-and-Hiberanae
```

### 2. Create a database

Create the database used by the local configuration:

```sql
CREATE DATABASE orm_practice;
```

### 3. Configure database credentials

Open `src/main/resources/hibernate.cfg.xml` and update the JDBC settings for your local MySQL instance.

Example:

```xml
<property name="jakarta.persistence.jdbc.driver"
          value="com.mysql.cj.jdbc.Driver"/>
<property name="jakarta.persistence.jdbc.url"
          value="jdbc:mysql://localhost:3306/orm_practice"/>
<property name="jakarta.persistence.jdbc.user"
          value="YOUR_MYSQL_USERNAME"/>
<property name="jakarta.persistence.jdbc.password"
          value="YOUR_MYSQL_PASSWORD"/>
```

**Security note:** Keep real database credentials out of source control. Use environment variables or a local, untracked configuration for personal credentials. Never commit passwords or production connection details.

### 4. Build the project

```bash
mvn clean compile
```

To resolve dependencies and package the project:

```bash
mvn clean package
```

### 5. Run an example

Run the relevant class from your IDE, or use Maven's exec plugin if it is configured in your local environment. Examples are individual Java classes; select the class that corresponds to the topic you want to explore.

## Learning Roadmap

A suggested order for exploring the repository:

1. **ORM foundations:** entity classes, annotations, identifiers, and table mapping.
2. **Persistence operations:** insert, retrieve, update, delete, session lifecycle, and transactions.
3. **Persistence-context behavior:** dirty checking, flushing, and entity state transitions.
4. **Relationships:** one-to-one, one-to-many, many-to-one, many-to-many, and cascade behavior.
5. **Advanced mapping:** embedded objects and inheritance strategies.
6. **Querying:** HQL, JPQL, joins, fetch joins, and projections.
7. **Performance:** lazy loading, the N+1 problem, and batch processing.
8. **Concurrency:** optimistic and pessimistic locking.

## Important Notes

- The repository is a collection of focused examples for learning Hibernate concepts; it is not presented as a complete production-ready application.
- Database schema and sample data requirements may vary by demo. Review the relevant entity classes and test/demo class before running it.
- The checked-in persistence configuration must be reviewed and configured for your own environment before execution.
- SQL output and Hibernate statistics can help you understand the SQL generated by ORM operations.

## Concepts Worth Understanding

| Concept | What to investigate |
| --- | --- |
| Entity lifecycle | Transient, persistent, detached, and removed states |
| Persistence context | First-level cache and identity management |
| Dirty checking | How Hibernate detects changes to managed entities |
| Flush vs. commit | Synchronizing in-memory changes with the database vs. completing a transaction |
| Cascading | Propagating persistence operations across associations |
| Fetching | Lazy and eager loading trade-offs |
| N+1 selects | Why repeated association loading can cause excess SQL |
| Locking | Managing concurrent updates safely |

## Author

**Premkumar V**  
GitHub: [@techpremkumar](https://github.com/techpremkumar)

---

If you are learning Hibernate, use the examples as a companion: run one topic at a time, inspect the generated SQL, and experiment with the mapping or query to observe how the persistence provider behaves.
