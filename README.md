# 🛒 E-Commerce Management System - Microservices Architecture

A modern, scalable e-commerce platform built with microservices architecture, designed for high-performance online retail operations and seamless shopping experiences.

## 🎯 Overview

This project is a comprehensive e-commerce management system that leverages modern microservices architecture to deliver a scalable, maintainable, and efficient platform for online retail operations. The platform supports real-time inventory management, secure transactions, order processing, and personalized customer experiences.

### What It Does

- **Product Management**: Comprehensive product catalog with categorization, search, and AI-powered recommendations
- **Order Processing**: End-to-end order management from cart to delivery with real-time status tracking
- **Customer Management**: User authentication, profile management, and purchase history tracking
- **Inventory Management**: Real-time stock tracking, automated updates, and low-stock alerts
- **Shopping Cart**: Session-based cart management with high-performance Redis caching
- **Promotions & Discounts**: Flexible promotion engine with coupon codes and automatic discount application
- **Delivery Management**: Shipment tracking, delivery status updates, and logistics coordination
- **Staff Management**: Employee accounts with role-based access control and administrative functions
- **Payment Integration**: Secure payment processing for online transactions
- **Recommendation Engine**: AI/ML-powered product recommendations and personalized shopping experiences

## 🏗️ Architecture

The application follows a **microservices architecture pattern** with the following design principles:

- **Service Independence**: Each microservice operates independently with its own database
- **Event-Driven Communication**: Services communicate asynchronously via Apache Kafka
- **API Gateway Pattern**: Centralized entry point for all client requests with load balancing
- **Service Discovery**: Dynamic service registration and discovery using Netflix Eureka
- **Distributed Caching**: Redis for session management and high-performance caching
- **Containerization**: Docker support for consistent deployment across environments

### Architecture Diagram

```
┌─────────────┐
│   Clients   │
│ (Web/Mobile)│
└──────┬──────┘
       │
       ▼
┌─────────────────────┐
│  Gateway Service    │  ◄─── API Gateway (Routing, Load Balancing)
│    (Port 8080)      │
└──────┬──────────────┘
       │
       ├──────────────────┐
       │                  │
       ▼                  ▼
┌──────────────┐   ┌─────────────┐
│   Service    │   │    Redis    │
│   Registry   │   │   (Cache)   │
│ (Eureka:8761)│   │ (Port 6379) │
└──────┬───────┘   └─────────────┘
       │
       │ Service Discovery
       │
┌──────┴──────────────────────────────────────────────────┐
│                   Microservices Layer                    │
├────────────┬────────────┬────────────┬──────────────────┤
│    Auth    │  Product   │   Order    │   Customer       │
│   & Staff  │    Mgmt    │    Mgmt    │     Mgmt         │
├────────────┼────────────┼────────────┼──────────────────┤
│ Auth (8081)│Product     │Order       │ Customer (8083)  │
│Staff (8082)│  (8084)    │ (8087)     │                  │
│            │Inventory   │Cart (8086) │                  │
│            │  (8085)    │Delivery    │                  │
│            │Promotion   │ (8088)     │                  │
│            │  (8090)    │            │                  │
│            │Recommend   │            │                  │
│            │  (8089)    │            │                  │
└────────────┴────────────┴────────────┴──────────────────┘
       │
       ▼
┌──────────────────────────────────────┐
│     Data Persistence Layer           │
│  PostgreSQL (Per-Service Pattern)    │
└──────────────────────────────────────┘
```

## 🛠️ Tech Stack

### Backend Framework
- **Spring Boot 3.3.4**: Core framework for building microservices
- **Spring Cloud 2023.0.3**: Cloud-native patterns (Gateway, Config, Discovery)
- **Spring Security**: Authentication and authorization
- **Spring Data JPA**: Database access and ORM
- **Spring Kafka**: Event streaming and messaging

### Database & Caching
- **PostgreSQL**: Primary relational database
- **Redis 7.2**: Distributed caching and session management

### Message Broker
- **Apache Kafka**: Event streaming platform for asynchronous communication

### Security
- **JWT (JSON Web Tokens)**: Stateless authentication using jjwt 0.11.5
- **OAuth2**: Social login integration (Google, Facebook)
- **BCrypt**: Password hashing and encryption

### Development Tools
- **Lombok 1.18.36**: Reduce boilerplate code
- **MapStruct 1.5.5**: Object mapping and DTO conversion
- **Maven**: Dependency management and build automation
- **Docker & Docker Compose**: Containerization and orchestration
- **Spring Boot Actuator**: Monitoring and health checks

### Communication
- **RESTful APIs**: HTTP-based service communication
- **Spring Cloud OpenFeign**: Declarative REST clients
- **Spring WebFlux**: Reactive programming support
- **Spring Mail**: Email notifications

## 📦 Microservices

### 1. Authentication Service
**Port**: 8081  
**Purpose**: Centralized authentication and authorization
- User registration and login
- JWT token generation and validation
- Email verification and password reset
- OAuth2 social login (Google, Facebook)
- Role-based access control (RBAC)
- Session management with Redis

### 2. Gateway Service
**Port**: 8080  
**Purpose**: API Gateway and routing layer
- Single entry point for all client requests
- Request routing to appropriate microservices
- Load balancing and rate limiting
- Centralized CORS configuration
- Request/response logging

### 3. Staff Service
**Port**: 8082  
**Purpose**: Employee and staff management
- Staff account management
- Role-based permissions
- Department organization
- Administrative functions
- Staff activity tracking

### 4. Customer Service
**Port**: 8083  
**Purpose**: Customer profile and account management
- Customer registration and profiles
- Purchase history tracking
- Shipping address management
- Customer preferences
- Account settings

### 5. Product Service
**Port**: 8084  
**Purpose**: Product catalog and management
- Product CRUD operations with Redis caching
- Category and classification management
- Product search and filtering
- Image and metadata management
- Product reviews and ratings

### 6. Inventory Service
**Port**: 8085  
**Purpose**: Stock and warehouse management
- Real-time inventory tracking
- Automated stock updates
- Low-stock alerts and notifications
- Warehouse management
- Inventory reconciliation

### 7. Cart Service
**Port**: 8086  
**Purpose**: Shopping cart management
- Session-based cart with Redis
- Add/update/remove cart items
- Cart persistence across sessions
- Price calculation with discounts
- Cart expiration handling

### 8. Order Service
**Port**: 8087  
**Purpose**: Order processing and management
- Order creation and validation
- Order status tracking
- Payment processing coordination
- Event-driven order updates via Kafka
- Order history and reporting

### 9. Delivery Service
**Port**: 8088  
**Purpose**: Shipment and delivery management
- Delivery scheduling and tracking
- Shipment status updates
- Logistics coordination
- Delivery confirmation
- Return and refund handling

### 10. Recommendation Service
**Port**: 8089  
**Purpose**: AI-powered product recommendations
- Collaborative filtering algorithms
- Personalized product suggestions
- Trending products analysis
- Customer behavior tracking
- Cross-sell and upsell recommendations

### 11. Promotion Service
**Port**: 8090  
**Purpose**: Discount and promotion management
- Coupon code generation and validation
- Automatic discount application
- Promotion campaign management
- Usage tracking and analytics
- Loyalty program integration

### 12. Service Registry
**Port**: 8761  
**Purpose**: Service discovery and health monitoring
- Netflix Eureka Server
- Dynamic service registration
- Health check endpoints
- Service instance tracking
- Load balancing support

## ✨ Key Features

### 🔐 Security
- JWT-based stateless authentication
- OAuth2 social login integration
- Secure password storage with BCrypt
- Role-based access control (RBAC)
- API rate limiting and throttling

### ⚡ Performance
- Redis caching for frequently accessed data
- Database connection pooling
- Asynchronous event processing with Kafka
- Optimized database queries with JPA
- Lazy loading and pagination

### 📊 Scalability
- Horizontal scaling of individual microservices
- Load balancing through API Gateway
- Stateless service design
- Event-driven architecture for loose coupling
- Container orchestration with Docker

### 🔄 Reliability
- Service health monitoring with Actuator
- Graceful degradation
- Transaction management
- Data consistency with event sourcing
- Automated retry mechanisms

## 💻 Development

### Project Structure

```
spring/
├── Auth_Service/              # Authentication & authorization
├── Staff_Service/             # Staff management
├── Customer_Service/          # Customer management
├── Product_Service/           # Product catalog
├── Inventory_Service/         # Stock management
├── Cart_Service/              # Shopping cart
├── Order_Service/             # Order processing
├── Delivery_Service/          # Shipment tracking
├── Promotion_Service/         # Discounts & promotions
├── Recommendation_Service/    # AI recommendations
├── Gateway_Service/           # API Gateway
├── Service_Registry/          # Eureka Server
├── docker-compose.yml         # Infrastructure setup
├── pom.xml                    # Parent POM
└── .env                       # Environment variables
```

### Code Style

The project follows standard Java and Spring Boot conventions:
- Use Lombok annotations to reduce boilerplate
- Follow REST API naming conventions
- Use DTOs for data transfer between layers
- Implement proper exception handling with custom exceptions
- Apply MapStruct for entity-DTO conversions
- Follow database-per-service pattern for data isolation
