
# ServerOps DevOps Lab — Architecture

## 1. Project Overview

ServerOps DevOps Lab is a practical learning project focused on
Linux administration, backend development and DevOps technologies.

The application will simulate a server-management platform where
users can register servers, view server information and manage
server records through a REST API.

The project will be developed incrementally, starting with a
Spring Boot backend and PostgreSQL database, followed by
Docker, CI/CD, Kubernetes and monitoring solutions.

## 2. Problem Statement

Managing server information manually can lead to inconsistent
records, duplicated data and difficulties tracking infrastructure.

The ServerOps application will provide a centralized interface
for storing and managing basic server information.

Initially, server status will represent stored application data.
Real-time availability monitoring will be introduced in later phases.

## 3. Target Users

The application is intended for:

- System administrators
- DevOps engineers
- Backend developers
- IT students learning infrastructure management

## 4. MVP — Minimum Viable Product

The first version of the application will support:

- Application health-check endpoint
- Listing registered servers
- Retrieving a server by ID
- Registering a new server
- Updating an existing server
- Deleting a server
- Persisting server information in PostgreSQL

The initial version will expose functionality through a REST API.
A graphical user interface is not required for the MVP.

## 5. Functional Requirements

FR-01: The application shall expose a health-check endpoint.

FR-02: The application shall return a list of registered servers.

FR-03: The application shall return server details by ID.

FR-04: The application shall allow registering a new server.

FR-05: The application shall allow updating server information.

FR-06: The application shall allow deleting a server.

FR-07: The application shall validate incoming server data.

FR-08: The application shall persist server records in PostgreSQL.

## 6. Non-Functional Requirements

NFR-01: The application shall use Java 21 and Spring Boot.

NFR-02: The application shall follow a layered backend architecture.

NFR-03: REST endpoints shall return appropriate HTTP status codes.

NFR-04: Database credentials shall not be committed to Git.

NFR-05: The application shall support Docker-based deployment.

NFR-06: The application shall include automated backend tests.

NFR-07: Configuration shall be separated from application code.

## 7. Out of Scope for the MVP

The following features are excluded from the initial version:

- Real-time server monitoring
- Automatic server discovery
- SSH-based server management
- User authentication and authorization
- Graphical frontend
- Kubernetes deployment
- Production-grade monitoring dashboards

These features may be introduced during later project phases.
