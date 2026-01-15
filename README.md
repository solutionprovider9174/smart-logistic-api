# Smart Logistic Backend API

This is a logistics and delivery management API built with Spring Boot.
The system handles shipment operations, package tracking, delivery workflows, user management, and real-time logistics processes.

It is designed with a scalable service-based architecture suitable for logistics platforms, warehouse systems, and transportation management solutions.

---

# Features

* Shipment and package management
* Delivery status tracking
* Sender and receiver management
* Delivery personnel assignment
* Product and inventory handling
* Email notification system
* Delivery history and audit logs
* Search and filtering
* Statistics and reporting
* RESTful API architecture

---

# Tech Stack

## Backend

* Java 17
* Spring Boot
* Spring Data JPA
* Hibernate

## Database

* PostgreSQL
* Liquibase

## API & Documentation

* REST API
* Swagger / OpenAPI

## Additional Tools

* Jakarta Validation
* JavaMailSender
* Maven

---

# System Architecture

The project follows a layered architecture:

```txt
Controller Layer
Service Layer
Repository Layer
Database Layer
```

Core modules include:

* Shipment Service
* Delivery Management
* Product Service
* Search Service
* Notification Service
* Statistics Service

---

# Main Functionalities

## Shipment Management

* Create and update shipments
* Track shipment status
* Assign deliveries to drivers
* Store delivery history

## Driver Operations

* Manage delivery personnel
* Zone-based shipment assignment
* Delivery workflow updates

## Notification System

* Automated email notifications
* Shipment creation alerts
* Status update messages
* Delivery assignment notifications

## Analytics

* Delivery statistics
* Zone-based reporting
* Shipment summaries

---

# API Features

* Pagination support
* Filtering and search
* Validation handling
* Centralized exception management
* Consistent API response structure

---
