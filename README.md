A backend-focused social media platform built with Java 21 and Spring Boot 3, designed with secure, production-style architecture rather than just basic CRUD operations. The project focuses on real-world backend concerns — authentication, database migrations, file storage, and API documentation — to reflect practices used in production systems.


Key Highlights:
Implemented JWT-based authentication and authorization using Spring Security to protect REST endpoints
Used Liquibase for version-controlled, repeatable database schema migrations across environments
Integrated Cloudinary for cloud-based image upload and storage (profile pictures/media)
Configured Spring Mail for email-based workflows such as account verification and notifications
Documented all REST APIs using springdoc-openapi (Swagger UI) for easy testing and consumption
Designed a dual-database setup — H2 for local development and Microsoft SQL Server for production — reflecting real-world environment separation
Applied Lombok and Spring Validation to keep the codebase clean and enforce request-level data integrity
