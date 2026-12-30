# ORM & Hibernate Fundamentals

A practical Java learning repository covering **Object–Relational Mapping (ORM)** with **Hibernate ORM 6** and **Jakarta Persistence (JPA)**. It contains small, topic-focused examples for entity mapping, persistence operations, relationships, queries, fetching, caching, batching, and concurrency.

> **Purpose:** Hands-on learning and interview revision  
> **Language:** Java 21  
> **Build:** Apache Maven  
> **ORM:** Hibernate ORM 6.6.15.Final  
> **Persistence API:** Jakarta Persistence  
> **Database:** MySQL  
> **Author:** Premkumar V

## What you'll learn

| Area | Topics demonstrated |
| --- | --- |
| ORM foundations | Entity mapping, identifiers, CRUD, sessions, persistence context |
| Persistence lifecycle | Transient, persistent, detached and removed states; dirty checking; flush |
| Relationships | One-to-one, many-to-many, cascade operations and embedded values |
| Inheritance | Entity inheritance strategies |
| Querying | HQL, JPQL, joins, aggregate queries, pagination, native SQL and Criteria API |
| Fetching & performance | Lazy/eager loading, fetch joins, N+1 selects and batch inserts |
| Caching | First-level cache, second-level cache and query-cache examples |
| Concurrency | Optimistic and pessimistic locking |
| Projections | DTO-based query results |

## Repository structure

```text
ORM-and-Hiberanae/
├── pom.xml
├── README.md
└── src/main/
    ├── java/
    │   ├── BatchDemo/          # Batch insert examples
    │   ├── CascadeDemo/        # Cascade operations
    │   ├── EmbeddedDemo/       # Embeddables, Criteria API and cache examples
    │   ├── EntityRelationship/ # One-to-one relationship
    │   ├── Fetching/           # Fetch strategies
    │   ├── HQLDemo/            # HQL queries
    │   ├── InheritanceDemo/    # Inheritance mapping
    │   ├── JPQLDemo/           # JPQL queries and fetch joins
    │   ├── LockingDemo/        # Locking and DTO projections
    │   ├── ManyToMany/         # Many-to-many relationship
    │   ├── NPlusOne/           # N+1 select demonstration
    │   └── org/example/        # Core entities and Hibernate utility
    └── resources/
        ├── META-INF/persistence.xml
        └── hibernate.cfg.xml
```

The examples are independent learning exercises, not one production application. Check each class before running it because some demos expect particular tables or sample data.

## Prerequisites

- JDK 21
- Apache Maven
- MySQL Server
- IntelliJ IDEA, Eclipse, or another Java IDE (optional)

## Getting started

### 1. Clone

```bash
git clone https://github.com/techpremkumar/ORM-and-Hiberanae.git
cd ORM-and-Hiberanae
```

### 2. Create a local database

```sql
CREATE DATABASE orm_practice;
```

Some demos may use a different database name. Review the JDBC URL in the configuration used by that demo.

### 3. Configure your database credentials

Update the local values in the relevant configuration file:

- `src/main/resources/hibernate.cfg.xml` for examples using the Hibernate `SessionFactory` utility.
- `src/main/resources/META-INF/persistence.xml` for examples using Jakarta Persistence.

Replace the username and password placeholders with your local MySQL credentials. **Never commit real credentials.** Prefer environment-specific local configuration or environment variables in applications you extend from this project.

### 4. Build

```bash
mvn clean compile
```

Package the project:

```bash
mvn clean package
```

### 5. Run an example

Run the relevant class from your IDE after configuring its database and checking its entity/table requirements. These demos are not all wired to a single application entry point.

## Suggested learning path

1. Start with entity classes, `@Entity`, `@Id`, `@GeneratedValue`, and table mapping.
2. Practice CRUD operations and understand `Session`, `SessionFactory`, and transactions.
3. Learn entity states, the persistence context, dirty checking, flush, and commit.
4. Explore associations and owning-side rules for one-to-one and many-to-many mappings.
5. Compare cascade types and embedded value objects.
6. Write HQL and JPQL queries, joins, projections, and Criteria API queries.
7. Investigate lazy loading, fetch joins, the N+1 problem, batching, and caching.
8. Finish with optimistic and pessimistic locking.

## Important concepts

| Concept | Key idea |
| --- | --- |
| ORM | Maps object-oriented models to relational tables |
| JPA | Jakarta standard API/specification for persistence |
| Hibernate | ORM framework and a JPA provider |
| Persistence context | Tracks managed entities and their identity within a unit of work |
| Dirty checking | Detects changes to managed entities and synchronizes them during flush |
| Flush vs. commit | Flush sends pending changes to the database; commit completes the transaction |
| Cascade | Propagates selected entity operations across associations |
| Lazy loading | Loads an association when it is accessed, subject to session/context availability |
| N+1 problem | An initial query is followed by many additional queries for related data |
| Optimistic locking | Detects conflicting updates, commonly with a version field |
| Pessimistic locking | Uses database locks to coordinate concurrent access |

## Common commands

```bash
# Compile source
mvn clean compile

# Run the Maven test lifecycle
mvn test

# Create the packaged build
mvn clean package
```

## Notes

- Configure the correct database before running a demo.
- SQL output is useful for understanding the statements generated by Hibernate.
- Do not assume every example shares the same schema or sample data.
- This repository is intended for education and experimentation; review mappings, transaction boundaries, and configuration before reusing code in a production service.

## Author

**Premkumar V**  
[GitHub](https://github.com/techpremkumar)

---

If you are learning Hibernate, run one example at a time, inspect the generated SQL, and change the mapping or query to understand the effect.
