---
skill:
  name: "Backend .NET Interview Preparation"
  version: "1.0.0"
  author: "OpenAI"
  description: >
    Comprehensive backend .NET interview preparation roadmap covering
    Modern .NET, ASP.NET Core, APIs, databases, microservices, cloud,
    security, system design, DSA, testing, DevOps, and production-grade
    backend engineering concepts for product-based companies.

metadata:
  category: "Software Engineering"
  domain: "Backend Development"
  stack:
    - ".NET"
    - "ASP.NET Core"
    - "C#"
    - "SQL Server"
    - "Microservices"
    - "Azure"
    - "Docker"
    - "Kubernetes"
    - "Redis"
    - "RabbitMQ"
  interview_levels:
    - "Beginner"
    - "Intermediate"
    - "Advanced"
    - "Senior Backend Engineer"

learning_objectives:
  - "Master modern backend development using .NET"
  - "Build scalable and production-grade APIs"
  - "Understand distributed systems and microservices"
  - "Prepare for product-based company interviews"
  - "Develop strong problem-solving and system design skills"
---

# Backend .NET Interview Preparation

# 1. C# Fundamentals

## Core Language Concepts
- Variables and Data Types
- Value Types vs Reference Types
- Boxing and Unboxing
- Type Casting
- Nullable Types
- Constants and Readonly
- Enums
- Structs vs Classes
- Records
- Tuples

## OOP Concepts
- Encapsulation
- Abstraction
- Inheritance
- Polymorphism
- Composition vs Inheritance
- SOLID Principles
- Interfaces
- Abstract Classes
- Method Overloading
- Method Overriding
- Sealed Classes
- Static Classes

## Memory Management
- Stack vs Heap
- Garbage Collection
- Generations in GC
- IDisposable
- Finalizer
- using Statement
- Memory Leaks
- Weak References

## Advanced C#
- Delegates
- Events
- Lambda Expressions
- Expression Trees
- LINQ
- Extension Methods
- Reflection
- Attributes
- Generics
- Covariance and Contravariance
- Dynamic Keyword
- Async/Await
- Task Parallel Library (TPL)
- Cancellation Tokens
- Thread Safety
- Locking
- Concurrent Collections

---

# 2. ASP.NET Core

## ASP.NET Core Fundamentals
- Kestrel Server
- Middleware Pipeline
- Dependency Injection
- Configuration Management
- Environment Variables
- Logging
- Routing
- Model Binding
- Filters
- API Versioning

## REST API Development
- REST Principles
- CRUD Operations
- HTTP Methods
- Status Codes
- DTOs
- Validation
- FluentValidation
- Pagination
- Filtering
- Sorting
- API Documentation using Swagger/OpenAPI

## Authentication & Authorization
- JWT Authentication
- OAuth2
- OpenID Connect
- Identity Framework
- Role-Based Authorization
- Policy-Based Authorization
- Claims-Based Authentication
- Refresh Tokens
- API Security Best Practices

## Exception Handling
- Global Exception Middleware
- Custom Exceptions
- ProblemDetails
- Structured Error Responses
- Logging Exceptions

## Caching
- In-Memory Cache
- Distributed Cache
- Redis Cache
- Response Caching

---

# 3. Entity Framework Core

## EF Core Basics
- DbContext
- DbSet
- Migrations
- Relationships
- Lazy Loading
- Eager Loading
- Explicit Loading

## Database Design
- Normalization
- Denormalization
- Primary Keys
- Foreign Keys
- Composite Keys
- Indexes
- Constraints

## Advanced EF Core
- LINQ Queries
- Tracking vs No Tracking
- Transactions
- Unit of Work
- Repository Pattern
- Raw SQL Queries
- Stored Procedures
- Performance Optimization
- Bulk Operations

## Interview Topics
- N+1 Problem
- Connection Pooling
- Query Optimization
- EF Core vs Dapper
- CQRS with EF Core

---

# 4. SQL & Database Concepts

## SQL Fundamentals
- SELECT Queries
- JOINs
- GROUP BY
- HAVING
- ORDER BY
- Subqueries
- CTEs
- Window Functions

## Advanced Database Concepts
- ACID Properties
- CAP Theorem
- Isolation Levels
- Locks
- Deadlocks
- Transactions
- Indexing Strategies
- Query Execution Plans
- Partitioning
- Replication
- Sharding

## NoSQL
- MongoDB Basics
- Document Databases
- Key-Value Stores
- Eventual Consistency

---

# 5. Design Patterns

## Creational Patterns
- Singleton
- Factory
- Abstract Factory
- Builder

## Structural Patterns
- Adapter
- Facade
- Decorator
- Proxy

## Behavioral Patterns
- Strategy
- Observer
- Mediator
- Command

## Enterprise Patterns
- Repository Pattern
- Unit of Work
- CQRS
- Mediator Pattern
- Specification Pattern

---

# 6. System Design for Backend Engineers

## Core Concepts
- Scalability
- Availability
- Reliability
- Fault Tolerance
- Consistency
- Latency
- Throughput

## API Design
- REST vs GraphQL
- Idempotency
- Rate Limiting
- API Gateway

## Distributed Systems
- Load Balancing
- Service Discovery
- Circuit Breaker
- Retry Mechanisms
- Distributed Transactions
- Saga Pattern

## Caching Strategies
- Cache Aside
- Write Through
- Write Back
- CDN Concepts

## Messaging Systems
- RabbitMQ
- Kafka
- Azure Service Bus
- Event-Driven Architecture

---

# 7. Microservices

## Microservices Architecture
- Service Communication
- API Gateway
- Service Registry
- Configuration Management
- Centralized Logging
- Distributed Tracing

## Resilience Patterns
- Polly
- Retry Policies
- Circuit Breakers
- Timeout Handling

## Observability
- Serilog
- ELK Stack
- OpenTelemetry
- Grafana
- Prometheus

---

# 8. Cloud & DevOps

## Azure
- Azure App Service
- Azure Functions
- Azure Storage
- Azure SQL
- Azure Key Vault
- Azure DevOps

## Docker
- Dockerfile
- Docker Compose
- Multi-stage Builds
- Containerization Best Practices

## Kubernetes
- Pods
- Deployments
- Services
- Ingress
- ConfigMaps
- Secrets
- Autoscaling

## CI/CD
- GitHub Actions
- Azure Pipelines
- Jenkins
- Deployment Strategies

---

# 9. Testing

## Unit Testing
- xUnit
- NUnit
- MSTest
- Mocking
- Moq

## Integration Testing
- TestServer
- WebApplicationFactory
- Database Testing

## Best Practices
- AAA Pattern
- Test Isolation
- Mock vs Stub
- Code Coverage

---

# 10. Security

## Backend Security
- OWASP Top 10
- SQL Injection
- XSS
- CSRF
- CORS
- HTTPS
- Secure Headers

## Authentication Security
- Password Hashing
- BCrypt
- JWT Security
- Token Expiration
- Secure Cookies

---

# 11. Data Structures & Algorithms

## Core DSA
- Arrays
- Linked Lists
- Stacks
- Queues
- Trees
- Graphs
- Heaps
- HashMaps
- Tries

## Algorithms
- Binary Search
- Recursion
- Backtracking
- Sliding Window
- Two Pointers
- Greedy
- Dynamic Programming
- Graph Algorithms

## Interview Platforms
- LeetCode
- HackerRank
- Codeforces
- GeeksforGeeks

---

# 12. Backend Project Expectations

## Must-Have Features
- Authentication & Authorization
- Logging
- Exception Handling
- Validation
- Pagination
- Caching
- Testing
- Dockerization
- CI/CD

## Resume-Worthy Projects
- E-Commerce Backend
- Banking System
- Hospital Management System
- Expense Tracker
- Order Management System
- Chat Application
- URL Shortener

---

# 13. Production Grade Backend Practices

## Code Quality
- Clean Architecture
- Layered Architecture
- Domain-Driven Design
- Naming Conventions
- Code Reviews

## Performance Optimization
- Async Programming
- Database Optimization
- Caching
- Load Testing

## Monitoring
- Health Checks
- Metrics
- Alerting
- Log Aggregation

---

# 14. Frequently Asked Interview Questions

## C#
- Difference between Task and Thread?
- What is async/await internally?
- Explain delegates and events.
- Difference between IEnumerable and IQueryable?
- What is dependency injection?

## ASP.NET Core
- Explain middleware pipeline.
- How JWT authentication works?
- What is model binding?
- Explain filters in ASP.NET Core.

## Database
- What are indexes?
- Explain normalization.
- Difference between clustered and non-clustered index.
- What causes deadlocks?

## System Design
- Design URL Shortener.
- Design Notification System.
- Design Banking Backend.
- Design Chat System.

---

# 15. Senior Backend Topics

## Advanced Architecture
- Event Sourcing
- CQRS
- Hexagonal Architecture
- Clean Architecture

## Scalability
- Horizontal Scaling
- Distributed Caching
- High Availability
- Multi-region Deployment

## Leadership
- Mentoring
- Architecture Decisions
- Technical Documentation
- Estimation & Planning

---

# 16. Recommended Interview Preparation Flow

## Phase 1
- C# Fundamentals
- OOP
- SQL Basics
- ASP.NET Core APIs

## Phase 2
- EF Core
- Authentication
- Exception Handling
- Testing

## Phase 3
- System Design
- Microservices
- Docker & Kubernetes
- Azure

## Phase 4
- LeetCode
- Mock Interviews
- Resume Projects
- HR Preparation

---

# 17. Recommended Tools

## Development
- Visual Studio
- VS Code
- Rider
- Postman

## Database
- SQL Server
- PostgreSQL
- MongoDB
- Redis

## DevOps
- Docker
- Kubernetes
- GitHub Actions

---

# 18. Interview Readiness Checklist

- Strong in C# fundamentals
- Comfortable with ASP.NET Core APIs
- Good understanding of SQL and indexing
- Can build secure APIs
- Understands system design basics
- Knows microservices architecture
- Familiar with cloud deployment
- Solved 200+ DSA problems
- Built at least 2 production-grade projects
- Can explain design decisions confidently
