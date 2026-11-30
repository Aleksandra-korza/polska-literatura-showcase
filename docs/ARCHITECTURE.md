# System Architecture

## Polska Literatura — Mobile Application

## 1. Overview

Polska Literatura is a mobile application designed to connect readers interested in Polish literature through a shared digital platform.

The application provides a book catalog, reading progress tracking, virtual reading rooms, real-time discussions and content management capabilities.

The system follows a client-server architecture consisting of several main components:

- **Mobile application** — user interface, navigation and client-side application logic.
- **Backend API** — server-side business logic, validation, administrative operations and scheduled tasks.
- **Database and backend services** — persistent data storage, authentication and real-time capabilities.
- **External integrations** — analytics, notifications and advertising services.

The application is built with React Native and Expo on the client side, and Python with FastAPI on the backend. Supabase provides PostgreSQL database services and real-time functionality.

## 2. High-Level Architecture

The following diagram illustrates the main components and their relationships.

```mermaid
flowchart TB
    subgraph CLIENT["Mobile Client"]
        UI["React Native + Expo"]
        ROUTER["Expo Router"]
        STATE["Zustand"]
        API_CLIENT["API Client"]
        SUPA_CLIENT["Supabase Client"]
    end

    subgraph BACKEND["Backend Services"]
        API["FastAPI REST API"]
        VALIDATION["Request Validation<br/>Pydantic"]
        BUSINESS["Business Logic"]
        ADMIN["Administrative Endpoints"]
        JOBS["Scheduled Tasks<br/>APScheduler"]
    end

    subgraph DATA["Data Layer"]
        DB[("PostgreSQL<br/>Supabase")]
        AUTH["Supabase Auth"]
        REALTIME["Supabase Realtime"]
    end

    subgraph EXTERNAL["External Services"]
        FIREBASE["Firebase Analytics"]
        ADMOB["Google AdMob"]
    end

    UI --> ROUTER
    UI --> STATE
    UI --> API_CLIENT
    UI --> SUPA_CLIENT

    API_CLIENT --> API
    API --> VALIDATION
    VALIDATION --> BUSINESS
    BUSINESS --> DB
    ADMIN --> API
    JOBS --> DB

    SUPA_CLIENT --> AUTH
    SUPA_CLIENT <--> REALTIME
    REALTIME <--> DB

    UI --> FIREBASE
    UI --> ADMOB
```

The diagram represents the logical architecture and major integrations. It is not intended to describe every internal request or deployment detail.

## 3. Mobile Application

**Technology:** React Native, Expo, TypeScript.

The mobile application is the primary interface for readers and other platform users.

### Main responsibilities

- Displaying the book catalog and book details.
- Providing reading and progress-tracking functionality.
- Supporting reading rooms and community discussions.
- Managing user interactions and application state.
- Providing authentication-related screens and user flows.
- Communicating with backend services.
- Displaying administrative functionality where authorized.

### Application structure

The frontend is organized around feature-based screens and reusable components.

The main areas include:

| Area | Responsibility |
|---|---|
| `app/(tabs)` | Main application navigation and primary screens |
| `app/auth` | Authentication screens |
| `app/book` | Book details |
| `app/reading-rooms` | Reading rooms and discussions |
| `app/reader` | Reading experience |
| `app/admin` | Administrative functionality |
| `components` | Reusable UI components |
| `lib` | API utilities, localization and state stores |

### Navigation

Expo Router provides file-based navigation.

This approach organizes screens around the application structure and makes navigation easier to maintain as new features are added.

### State Management

Zustand is used for client-side state management.

It helps organize application state and share data between screens and components without introducing unnecessary complexity.

### API and Service Communication

The mobile client uses a dedicated API client for communication with the backend.

The Supabase client is also integrated into the application for supported backend services, including authentication and real-time functionality.

## 4. Backend Services

**Technology:** Python, FastAPI, Pydantic, Uvicorn.

The backend provides server-side functionality and supports application operations that require centralized processing.

### Main responsibilities

- Exposing REST API endpoints.
- Validating incoming data.
- Implementing server-side business logic.
- Supporting administrative operations.
- Managing application-related data operations.
- Handling scheduled background tasks.
- Integrating with external services.

### API Layer

FastAPI is used to build the backend API.

Pydantic models provide request and data validation, helping maintain consistent data structures and reject invalid input.

Uvicorn serves the application as an ASGI server.

### Administrative API

A separate set of administrative endpoints supports functionality such as:

- User management and moderation.
- Book catalog management.
- Reading room management.
- Administrative dashboard data.
- Application statistics.

### Background Processing

APScheduler is used for scheduled tasks, including automated monthly statistics processing.

Additional backend utilities support caching and application performance.

## 5. Data Layer

**Technology:** PostgreSQL, Supabase.

PostgreSQL is used as the relational database for application data.

The database is managed through Supabase services.

### Main data entities

The project documentation identifies the following database tables:

| Entity | Purpose |
|---|---|
| `users` | User accounts |
| `works` | Book catalog |
| `reading_rooms` | Reading rooms |
| `reading_room_participants` | Reading room membership |
| `reading_room_messages` | Discussion messages |
| `favorites` | User's favorite books |
| `monthly_stats` | Monthly application statistics |

### Data Access

The application uses Supabase services and backend API endpoints to work with application data.

Row Level Security (RLS) policies are configured for database tables to restrict access to data according to the defined policies.

This provides an additional database-level security layer alongside application-level validation and authentication.

## 6. External Integrations

### Firebase

Firebase services are integrated into the application.

The project uses Firebase Analytics to collect application usage information and Firebase Admin SDK on the backend for supported administrative and notification-related operations.

Tracked events include:

- Application opens.
- Screen views.
- User engagement.
- Book views.
- Reading room participation.
- Reading progress updates.
- Advertising interactions.

### Google AdMob

Google AdMob is integrated for application monetization.

Advertising placements are distributed across selected application screens.

The administrative functionality also includes advertising-related monitoring.

### Supabase Services

Supabase provides:

- PostgreSQL database services.
- Authentication.
- Real-time capabilities.
- Row Level Security policies.

## 7. Infrastructure and Deployment

The production architecture uses a combination of cloud and server-based services.

| Component | Technology | Responsibility |
|---|---|---|
| Mobile application | Expo / React Native | Android application |
| Backend hosting | VPS | Backend application hosting |
| API server | Uvicorn | Running the FastAPI application |
| Reverse proxy | Nginx | Backend request routing |
| Database | Supabase / PostgreSQL | Persistent data storage |
| Real-time services | Supabase | Real-time functionality |
| Analytics | Firebase | Application analytics |
| Advertising | Google AdMob | Application monetization |
| HTTPS | Let's Encrypt | TLS certificates |

The backend is deployed separately from the mobile application.

The Android application is built for production using Expo Application Services (EAS Build) and distributed through Google Play.

## 8. Security Considerations

The project documentation describes several security mechanisms:

- JWT-based authentication.
- Supabase Row Level Security policies.
- Server-side input validation with Pydantic.
- API rate limiting.
- CORS configuration.
- HTTPS communication.
- Environment variables for sensitive configuration.
- Firebase Admin SDK for protected server-side operations.
- GDPR consent management.

Security is addressed at multiple levels: authentication, API validation, database access policies and production configuration.

## 9. Architectural Summary

Polska Literatura combines a cross-platform mobile client, a Python backend and managed database services into one application.

The architecture separates mobile presentation and client-side state from backend processing and persistent data storage.

This structure supports the application's main capabilities:

- Book catalog and reading experience.
- Reading progress and favorites.
- Reading communities and discussions.
- User and content management.
- Administrative dashboards and statistics.
- External analytics and monetization integrations.

The project provided practical experience in understanding how frontend, backend, database services and production infrastructure work together in a real mobile product.

---

*This document presents a high-level view of the application architecture. Internal infrastructure details, production credentials and private configuration are intentionally excluded.*