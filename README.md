# Business Growth System

A comprehensive and modern enterprise resource planning and e-commerce backend system designed to power and scale business growth effectively. 

## Features

- **Comprehensive Dashboard:** Gain deep insights into your business metrics at a glance.
- **Product Management:** Complete lifecycle management for products, categories, and inventory.
- **Order Management:** Track, process, and fulfill orders with integrated payment systems.
- **User & Role Management:** Role-based access control (RBAC) ensuring secure operations.
- **Marketing & Promotions:** Manage flash sales, coupons, and discounts seamlessly.
- **Microservice Architecture:** Highly scalable and maintainable codebase built on modern Java frameworks.

## Tech Stack

- **Backend:** Java 17, Spring Boot, Spring Security, MyBatis
- **Database:** MySQL, Redis
- **Storage:** MinIO / Aliyun OSS
- **Messaging:** RabbitMQ
- **Documentation:** SpringDoc / OpenAPI

## Installation

### Prerequisites

Ensure you have the following installed on your local machine:
- JDK 17 or higher
- Maven 3.x
- MySQL 8.x
- Redis 7.x
- Docker (optional, for containerized deployments)

### Environment Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/sidhantpande/Business-Growth-System.git
   cd Business-Growth-System
   ```

2. Initialize the Database:
   - Create a MySQL database.
   - Run the initial SQL scripts located in the `document/sql` directory to set up the schema and seed data.

3. Configure Application Properties:
   - Update `application-dev.yml` (or your active profile) with your local database, Redis, and message broker credentials.

4. Build the Project:
   ```bash
   mvn clean install
   ```

## Usage

Start the main administrative backend service:

```bash
cd mall-admin
mvn spring-boot:run
```

Access the API documentation locally via Swagger UI:
`http://localhost:8080/swagger-ui.html`

## Folder Structure

```
Business-Growth-System/
├── mall-admin/       # Administrative backend service
├── mall-portal/      # Frontend portal API service
├── mall-search/      # Elasticsearch service for fast querying
├── mall-security/    # Security, JWT, and authentication logic
├── mall-common/      # Shared utilities and configurations
├── mall-mbg/         # MyBatis Generator tools and generated code
├── mall-demo/        # Demo implementations and tutorials
└── document/         # Documentation, SQL scripts, and reference materials
```

## Deployment

The system is fully containerized. To deploy using Docker:

1. Build the Docker images using the provided Maven plugin configuration.
2. Ensure you have your environment variables set correctly or mapped through Docker secrets.
3. Run `docker-compose up -d` using the configurations provided in `document/docker`.

## Future Improvements

- Implementation of a distributed transaction manager.
- Kubernetes native deployment manifests (Helm charts).
- Extended analytical reports in the dashboard.

## Contributing Guidelines

1. Fork the repository.
2. Create your feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

Please ensure all tests pass and your code adheres to our formatting guidelines before submitting.

## License

Distributed under the MIT License. See `LICENSE` for more information.

## Author

**Sidhant Pande**
GitHub: [@sidhantpande](https://github.com/sidhantpande)
