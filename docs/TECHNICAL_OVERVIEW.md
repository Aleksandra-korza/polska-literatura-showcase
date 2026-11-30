# Technical Overview

## Polska Literatura — Mobile Application

## 1. Project Summary

Polska Literatura is an independently developed mobile application for the Polish literature community.

The application brings together readers, books and reading communities through a set of features that includes:

- A catalog of Polish books.
- Reading progress tracking.
- Personal favorites.
- Virtual reading rooms.
- Real-time discussions.
- Publisher content submission.
- Administrative tools and analytics.

The project was developed from the initial concept to a production release on Google Play.

**Project characteristics:**

| Property | Details |
|---|---|
| Project type | Independent mobile application |
| Platform | Android |
| Development framework | React Native + Expo |
| Main language | TypeScript |
| Backend | Python + FastAPI |
| Database | PostgreSQL / Supabase |
| State management | Zustand |
| Release | Google Play |
| Application ID | `com.polishliterature.app` |

## 2. Technology Stack

### Mobile Development

| Technology | Purpose |
|---|---|
| React Native | Cross-platform mobile UI development |
| Expo | Mobile development environment and build tooling |
| TypeScript | Static typing and maintainable application code |
| Expo Router | File-based navigation |
| Zustand | Client-side state management |
| Supabase Client | Access to Supabase services |
| React Native Chart Kit | Charts in the administrative dashboard |

### Backend Development

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| FastAPI | REST API development |
| Pydantic | Request and data validation |
| Uvicorn | ASGI application server |
| APScheduler | Scheduled background tasks |
| Firebase Admin SDK | Server-side Firebase integration |

### Database and Services

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational database |
| Supabase | Managed database and backend services |
| Supabase Auth | Authentication |
| Supabase Realtime | Real-time application functionality |
| Firebase Analytics | Application usage analytics |
| Google AdMob | Mobile advertising and monetization |

### Infrastructure

| Technology | Purpose |
|---|---|
| VPS | Backend hosting |
| Nginx | Reverse proxy |
| Let's Encrypt | HTTPS certificates |
| Expo EAS Build | Android production builds |
| Git | Version control |

## 3. Mobile Application Development

### React Native and Expo

The mobile application is developed with React Native and Expo.

This combination provides a structured environment for building mobile interfaces and preparing production Android builds.

The application uses a feature-oriented screen structure, separating areas such as authentication, books, reading rooms, reader functionality and administration.

### TypeScript

TypeScript is used throughout the mobile application.

Its role includes:

- Defining data structures.
- Improving consistency between components.
- Making application logic easier to understand.
- Helping identify type-related issues during development.
- Supporting maintainability as the application grows.

### Navigation with Expo Router

Expo Router provides file-based navigation.

The screen structure follows the application feature organization, including:

- Main tab navigation.
- Authentication.
- Book details.
- Reading rooms.
- Reader screens.
- Administrative screens.

### State Management with Zustand

Zustand is used to manage client-side application state.

It provides a lightweight way to share and update state across screens and components.

## 4. Backend Development

### FastAPI

The backend is implemented in Python using FastAPI.

It provides REST API endpoints for application functionality and administrative operations.

The backend is responsible for server-side processing rather than placing all application logic in the mobile client.

### Data Validation with Pydantic

Pydantic models are used to validate incoming data and maintain consistent data structures.

Validation helps prevent invalid data from entering application workflows and makes API behavior more predictable.

### Background Tasks with APScheduler

APScheduler supports scheduled backend operations.

One documented use case is automated monthly statistics processing.

### Backend Utilities

The backend also includes supporting modules for:

- Caching and performance optimization.
- Administrative endpoints.
- Monthly statistics.
- Firebase integration.
- Email-related services.

## 5. Database and Data Management

### PostgreSQL and Supabase

PostgreSQL is used as the main relational database.

Supabase provides managed database services and additional backend capabilities.

The documented data model includes:

| Table | Description |
|---|---|
| `users` | User accounts |
| `works` | Book catalog |
| `reading_rooms` | Reading communities |
| `reading_room_participants` | Membership information |
| `reading_room_messages` | Reading room discussions |
| `favorites` | Favorite books |
| `monthly_stats` | Application statistics |

### Row Level Security

Row Level Security policies are configured for database tables.

These policies provide database-level access restrictions and help ensure that users can access only the data permitted by the configured rules.

## 6. Application Features and Technical Implementation

### Book Catalog

The catalog allows users to explore Polish literature and open individual book details.

The application supports a catalog containing more than 1,000 book entries, according to the project documentation.

### Reading Progress and Favorites

Users can track their reading progress and save books to personal favorites.

These features connect the mobile interface with persistent application data.

### Reading Rooms

Reading Rooms are virtual book clubs where users can join communities and participate in shared reading activities.

The functionality includes:

- Creating and joining reading rooms.
- Managing room participants.
- Reading schedules.
- Community discussions.
- Room-related messages.

### Real-time Discussions

The application integrates Supabase Realtime for real-time functionality.

This supports communication features within reading communities.

### Administrative Dashboard

The application includes an administrative area with tools for managing:

- Users.
- Books.
- Reading rooms.
- Application statistics.
- Advertising-related metrics.

The dashboard includes charts and analytics-related views.

### Publisher Functionality

The application includes functionality for publishers to submit their own books and manage related content.

The project documentation also describes content rights management and book statistics.

## 7. Analytics and Monetization

### Firebase Analytics

Firebase Analytics is integrated to collect application usage events.

Documented event categories include:

- Application opens.
- Screen views.
- User engagement.
- Book views.
- Reading room participation.
- Reading progress updates.
- Advertising impressions and clicks.

### Google AdMob

Google AdMob is used for advertising monetization.

The integration includes multiple placements across application screens, such as the catalog, book details and reading room views.

The administrative area includes functionality for monitoring advertising-related metrics.

## 8. Performance and Reliability

The project documentation describes several performance-related approaches.

### Backend

- Response caching utilities.
- Database indexes.
- Connection pooling.
- Asynchronous operations.
- Query optimization.

### Mobile Application

- Image optimization.
- Lazy loading.
- Virtualized lists using FlashList.
- Zustand state management.
- Bundle size optimization.

These approaches are intended to improve responsiveness and resource usage as the application handles larger amounts of content.

## 9. Internationalization

The application supports two languages:

- Polish — primary language.
- English.

The localization structure is organized into translation files and a shared translation utility.

This allows application text to be maintained separately from UI components.

## 10. Production Build and Deployment

### Android Build

The production Android application is built using Expo Application Services (EAS Build).

The release process includes:

1. Preparing the Expo application configuration.
2. Configuring the production build profile.
3. Generating the Android production build.
4. Validating the release artifact.
5. Preparing the application for Google Play distribution.

### Backend Deployment

The backend is deployed separately from the mobile client.

The production setup includes:

- VPS hosting.
- Python virtual environment.
- FastAPI application served by Uvicorn.
- Nginx reverse proxy.
- HTTPS certificates.
- Environment-based configuration.

### Public Release

The application was published on Google Play.

**[View Polska Literatura on Google Play](https://play.google.com/store/apps/details?id=com.polishliterature.app)**

## 11. Security

The documented security measures include:

- JWT authentication.
- Row Level Security policies.
- Pydantic input validation.
- API rate limiting.
- CORS configuration.
- HTTPS.
- Environment-based secret configuration.
- Firebase Admin SDK for server-side operations.
- GDPR consent management.

These mechanisms address authentication, data access, request validation and secure production configuration.

## 12. Development Experience

Working on Polska Literatura provided practical experience across the full software development lifecycle.

The project involved:

- Translating a product idea into application functionality.
- Planning application structure and technology choices.
- Developing mobile screens and application state.
- Integrating backend APIs and external services.
- Working with relational data and authentication.
- Implementing community and administrative features.
- Testing application workflows and debugging issues.
- Preparing production builds.
- Deploying backend services.
- Publishing an application on Google Play.

An important part of the experience was understanding how individual technical components contribute to the behavior and reliability of a complete product.

## 13. Project Resources

- **[Google Play — Polska Literatura](https://play.google.com/store/apps/details?id=com.polishliterature.app)**
- **[Project Architecture](ARCHITECTURE.md)**
- **[Developer GitHub Profile](https://github.com/Aleksandra-korza)**

---

*This document is a technical overview of the published application. It intentionally excludes source code, production credentials, private infrastructure details and personal user data.*