## Introduction

The Customer Management Service is a RESTful API developed to manage customer-related operations within our platform. This service is designed with scalability, reliability, and maintainability in mind. The project began as a Modular Monolith with a Multi-Module Monolithic Architecture, designed to streamline development and maintain a clear separation of concerns within a single codebase. As we progressed, key modules—Customer Service and Fraud Service—were transitioned into microservices. These microservices now operate independently, each with its own build process, database, deployment pipeline, and Docker image, while still being part of the parent module. Additionally, we have integrated Eureka Server for service discovery, Notification Service for sending notifications, and switched from RestTemplate to Feign Client for microservice communication. Recently, we adopted an event-driven architecture to further decouple services, enhancing scalability and reliability. Distributed tracing with OpenTelemetry and Zipkin continues to provide robust observability and performance monitoring.


## Architecture

### Modular Monolith
The initial architecture was based on a Modular Monolith approach. This structure allowed us to maintain distinct modules within a single application while benefiting from:

- **Centralized Codebase:** Easier management of interdependent components.
- **Separation of Concerns:** Clear boundaries between different domains within the application, reducing complexity.

### Transition to Microservices
As the project evolved, we identified the need for certain modules to function more autonomously. Consequently, the Customer Service and Fraud Service were transformed into independent microservices, although they remain within the parent module of the monolith. These services now have:

- **Independent Build Processes:** Each service can be built and tested separately, minimizing interdependencies.
- **Dedicated Databases:** Each service manages its own database, following the Database per Service pattern.
- **Separate Deployment Pipelines:** The services can be deployed independently using Docker images, providing flexibility and scalability.
- **Inter-Service Communication:** We have transitioned from using RestTemplate to Feign Client for more efficient and declarative microservice communication.
- **Event-Driven Communication:** We transitioned from using synchronous API calls via RestTemplate and Feign Client to an event-driven architecture for some services. This allows these services to publish and subscribe to events, decoupling them further and enhancing system scalability where needed.
- **Distributed Tracing:** Implemented using OpenTelemetry to trace requests across services and send traces to Zipkin for comprehensive performance monitoring and troubleshooting.

### Current Architecture
The current architecture is a hybrid of a modular monolith and microservices, comprising:

- **Customer Service:** Handles customer data management and registration. It integrates with the Fraud Service to ensure that new registrations are not fraudulent before committing them to the database. The service also publishes events to the Notification Service to send notifications to users, using idempotency keys to ensure reliable and single processing of each event.
- **Fraud Service:** Dedicated to detecting and mitigating fraudulent activities, particularly during customer registration. Services are built, tested, and deployed independently, yet they remain part of the overall modular monolith, ensuring that they can interact seamlessly.
- **Eureka Server:** Facilitates service discovery, allowing services to find and communicate with each other dynamically.
- **Notification Service:** Manages sending notifications to users as part of the customer management process. It now operates based on events published by customer service, with idempotency keys ensuring that each notification is sent only once.
- **Feign Client:** Replaces RestTemplate for inter-service communication, offering a more streamlined and declarative approach.
- **Distributed Tracing:** Utilizes OpenTelemetry for tracing service interactions and sends traces to Zipkin for enhanced visibility into system performance.

## Containerization and Deployment

- **Docker:** Services are containerized using Docker, allowing for consistent builds and deployments.
- **Kubernetes (K8s):** All applications are deployed in Kubernetes, which manages orchestration and ensures high availability.

## Best Practices

We follow industry best practices to ensure the quality, reliability, and scalability of our system.

- **Code Quality**
  - **Modularization:** Each module and service is clearly defined, with responsibilities well-separated to maintain a clean codebase.
  - **Microservice Independence:** Despite being part of a monolith, our microservices are designed to operate independently, allowing for individual builds, tests, and deployments.

- **Testing**
  - **Unit and Integration Testing:** Both the Customer Service and Fraud Service have robust unit and integration tests to ensure that they function as expected.
  - **Test Scenarios:** Tests are written using the Given-When-Then format, which enhances readability and consistency.

- **Configuration Management**
  - **Separation of Configurations:** Configuration setups like Feign Client, RestTemplate, MockRestServiceServer, and others are managed separately to maintain modularity and ease of maintenance.

- **API / Event Design**
  - **Idempotency:** Both endpoints and event processing are designed with idempotency in mind. This ensures that repeated requests and event handling operations triggered by the same input are processed only once, preventing unintended duplicate actions and maintaining system consistency.

- **CI/CD Automation**
  - **Automation:** Automation is a critical aspect of our development workflow. We use CI/CD pipelines to ensure seamless integration and continuous delivery.
  - **Automated Builds:** Each service has its own automated build pipeline, ensuring that Docker images are consistently built and published.
  - **Testing Automation:** Automated tests are integrated into the CI/CD pipeline, catching issues early in the development cycle.
  - **Deployment Pipelines:** Services are deployed independently, with each having its own Docker image and deployment configuration.

## Technology Stack
- **Java:** The primary language used to develop our services.
- **Spring Boot:** The framework for building RESTful APIs.
- **Docker:** Used for containerizing and deploying our services.
- **Kubernetes (K8s):** For deployment and orchestration.
- **Eureka Server:** For service discovery.
- **Event-Driven Architecture:** Implemented to decouple services and enhance scalability and reliability.
- **Idempotency Keys:** Used to ensure that events and requests are processed uniquely and only once across services, preventing duplicates.
- **Feign Client:** For inter-service communication.
- **Distributed Tracing:** Implemented using OpenTelemetry and Zipkin for tracing and performance monitoring.
- **CI/CD Tools:** A set of tools used to automate our build, test, and deployment processes.

## Observability
Customer Service checks customers with Fraud Service via Feign Client, sends notifications via events, and registers data. Feign Client ensures synchronous verification and data integrity, while events manage notifications. Distributed tracing provides visibility into these interactions, showing the flow between services.


<img width="1512" alt="Screenshot 2024-09-13 at 10 02 48 AM" src="https://github.com/user-attachments/assets/63fbaf99-d2be-48ff-9c57-471c88645243">

<img width="1512" alt="Screenshot 2024-09-13 at 10 03 21 AM" src="https://github.com/user-attachments/assets/e738c2f4-5e9b-4106-8a92-ab927e679cab">
