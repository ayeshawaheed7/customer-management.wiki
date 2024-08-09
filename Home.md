# Introduction
The Customer Management Service is a RESTful API developed to manage customer-related operations within our platform. This service is designed with scalability, reliability, and maintainability in mind. This project began as a Modular Monolith with a Multi-Module Monolithic Architecture, designed to streamline development and maintain a clear separation of concerns within a single codebase. As we progressed, two key modules **Customer Service** and **Fraud Service** were transitioned into microservices. These microservices now operate independently, each with its own build process, database, deployment pipeline, and Docker image, while still being part of the parent module.

# Architecture
## Modular Monolith
The initial architecture was based on a Modular Monolith approach. This structure allowed us to maintain distinct modules within a single application while benefiting from:

* Centralized Codebase: Easier management of interdependent components.
* Separation of Concerns: Clear boundaries between different domains within the application, reducing complexity.

## Transition to Microservices
As the project evolved, we identified the need for certain modules to function more autonomously. Consequently, the Customer Service and Fraud Service were transformed into independent microservices, although they remain within the parent module of the monolith. These services now have:

* Independent Build Processes: Each service can be built and tested separately, minimizing interdependencies.
* Dedicated Databases: Each service manages its own database, following the Database per Service pattern.
* Separate Deployment Pipelines: The services can be deployed independently using Docker images, providing flexibility and scalability.

# Current Architecture
The current architecture is a hybrid of a modular monolith and microservices, comprising:

* Customer Service: Handles customer data management and registration. It integrates with the Fraud Service to ensure that new registrations are not fraudulent before committing them to the database.
* Fraud Service: Dedicated to detecting and mitigating fraudulent activities, particularly during customer registration.
Both services are built, tested, and deployed independently, yet they remain part of the overall modular monolith, ensuring that they can interact seamlessly.

# Best Practices
We follow industry best practices to ensure the quality, reliability, and scalability of our system.

## Code Quality
* Modularization: Each module and service is clearly defined, with responsibilities well-separated to maintain a clean codebase.
* Microservice Independence: Despite being part of a monolith, our microservices are designed to operate independently, allowing for individual builds, tests, and deployments.
## Testing
* Unit and Integration Testing: Both the Customer Service and Fraud Service have robust unit and integration tests to ensure that they function as expected.
* Test Scenarios: Tests are written using the Given-When-Then format, which enhances readability and consistency.


