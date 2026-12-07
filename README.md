# Johnatan Astudillo

**Senior Backend Software Engineer · Java · Spring Boot · Kafka**

I'm a backend engineer with 13+ years of software development experience, based in New York. I combine backend engineering with experience taking products from an initial idea through domain modeling, implementation, deployment, and production operation.

## Recent experience

My recent work centers on Java, Spring Boot, Kafka, and SQL databases for financial systems. At intive, I developed services supporting reconciliation, settlement, and accounting workflows, with a focus on improving operational processes, optimizing data processing and database queries, and building reliable backend integrations.

This work included parallel batch processing with Kafka, retries and idempotency, SQL Server optimization, and APIs for internal operations tools. I also supported production services through automated testing, CI/CD, monitoring, and incident analysis.

Earlier backend roles involved Node.js and TypeScript services, MongoDB aggregation pipelines, PostgreSQL, authentication, and AWS.

## From an idea to a working product

Alongside my work on engineering teams, I have independently built complete products: understanding operational needs, defining business rules, designing data models and APIs, building user interfaces, and deploying the resulting systems.

That experience informs how I approach backend engineering: understanding the product, its users, and the workflows each service supports.

## Selected projects and educational work

These projects complement my recent backend experience with examples of product development, AI applications, and geospatial software. The years place each project in my development trajectory, rather than marking its publication in this portfolio.

### Grimorio · 2026

A configurable AI assistant platform I built to support continuity across interactions through profile-driven context and memory policies. The architecture separates the web experience and backend infrastructure from a privately injected behavioral core, keeping the assistant's identity and knowledge outside the public repositories.

**Technologies:** TypeScript · Node.js · NestJS · React · Vite · MongoDB · OpenAI SDK · Clerk · REST/SSE · Docker

**Components and documentation:**

- **[Web frontend](https://github.com/fastuller88/grimorio-chat-frontend-release):** responsive conversation workspace, authenticated streaming, image attachments, voice transcription, and recovery after interruptions.
- **[Backend](https://github.com/fastuller88/grimorio-chat-backend-release):** owner-scoped data access, durable responses, idempotent submissions, configurable context and memory, and verified private-core injection.

The documentation covers ports and adapters, architecture diagrams, AI-assisted engineering practices, and request-preservation tests used to separate private behavior without changing prepared model requests.

### Carpool — Kombicar · 2023

An independent shared-travel and parcel-delivery product I built by adapting the transport-domain foundation developed for Tururuta. Drivers publish journeys, passengers search or request trips, and participants coordinate through proposals, automatic or driver-approved bookings, real-time availability, chat, and reputation.

**Technologies:** Node.js · Express · MongoDB · Vue.js · Socket.IO · Android WebView · iOS WKWebView · Firebase

**Components and documentation:**

- **[Web frontend](https://github.com/fastuller88/carpool-frontend-public):** trip publishing, discovery, passenger and parcel bookings, profiles, and chat.
- **[Backend](https://github.com/fastuller88/carpool-backend-public):** APIs, journey and reservation data, booking responses, notifications, and real-time communication.
- **[Android Mobile](https://github.com/fastuller88/carpool-android-mobile-public):** Android WebView integration, Firebase notifications, image selection, and connection handling.
- **[iOS Mobile](https://github.com/fastuller88/carpool-ios-mobile-public):** WKWebView integration, Firebase notifications, and notification-driven navigation.

The repositories document business rules, component architecture, MongoDB models, mobile integration, and workflow sequences.

I also automated frontend and backend deployment using **GitHub Actions, self-hosted runners, Nginx, and PM2**. The repositories explain the original delivery workflows and server configuration boundaries: [Frontend deployment](https://github.com/fastuller88/carpool-frontend-public/blob/main/docs/deployment.md) · [Backend deployment](https://github.com/fastuller88/carpool-backend-public/blob/main/docs/deployment.md).

### QGIS 3 introductory course · 2020

Spanish-language learning materials I prepared for an introductory QGIS course, covering GIS fundamentals, the QGIS interface, vector data, symbology, and classification through practical exercises. Some content is adapted from the official QGIS documentation, as credited in the course repository.

**Technologies:** QGIS 3 · GIS · Vector data · Cartography

**Materials and documentation:** [Course repository](https://github.com/fastuller88/curso-qgis-basico)

### SISURBANO and MESUÉ · 2019

I developed these QGIS tools for **LlactaLAB, Universidad de Cuenca**. SISURBANO calculates urban sustainability indicators covering the built environment, the biophysical environment, mobility, and socio-spatial conditions. MESUÉ supports spatial assessment of urban sustainability through an adaptation I developed from the existing **SSAM** tool.

These are university projects; the institutional repositories retain their documentation, ownership, and attribution, including the SSAM foundation of MESUÉ.

**Technologies:** Python · QGIS · Spatial analysis

**Components and documentation:**

- **[SISURBANO](https://github.com/llactalab/sisurbano):** urban sustainability indicators and spatial analysis.
- **[MESUÉ](https://github.com/llactalab/mesue):** spatial assessment of urban sustainability.

### Transport Platform — Tururuta and BuscarFly · 2018

An ecosystem connecting transport company operations with online passenger booking. I built the administrative and passenger-facing applications and their backend services. Tururuta manages routes, fares, vehicles, departure planning, reservations, and tickets; BuscarFly provides journey discovery, seat selection, and booking workflows connected to that inventory. Socket.IO distributes seat-selection updates among clients viewing the same departure.

**Technologies:** Node.js · Express · MongoDB · Vue.js · Socket.IO

**Components and documentation:**

- **Tururuta:** [Frontend](https://github.com/fastuller88/tururuta-frontend-public) · [Backend](https://github.com/fastuller88/tururuta-backend-public)
- **BuscarFly:** [Frontend](https://github.com/fastuller88/buscarfly-frontend-public) · [Backend](https://github.com/fastuller88/buscarfly-backend-public)
- **Ecosystem:** [Project overview](https://github.com/fastuller88/transport-platform) · [Architecture](https://github.com/fastuller88/transport-platform/blob/main/docs/architecture.md) · [User manual](https://github.com/fastuller88/tururuta-frontend-public/blob/master/docs/user-manual.md) · [Screen gallery](https://github.com/fastuller88/tururuta-frontend-public/blob/master/docs/screen-gallery.md)

The documentation follows business rules across the four applications, including route segments, seat availability, data models, and frontend/backend coordination.

## Technical focus

- **Backend:** Java, Spring Boot, REST APIs, microservices, Node.js, TypeScript.
- **Data and messaging:** Apache Kafka, SQL Server, PostgreSQL, MongoDB.
- **Testing and delivery:** JUnit, Mockito, Jenkins, OpenShift, Docker, AWS.
- **Product and geospatial development:** Vue.js, Socket.IO, Python, QGIS, PostGIS.

## Professional background

For my work history, education, and professional contact, visit [LinkedIn](https://www.linkedin.com/in/johnatan-astudillo-4b702533/).
