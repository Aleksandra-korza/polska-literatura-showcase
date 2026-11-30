# 📚 Polska Literatura — Mobile Application

### From Concept to Google Play | Full Development Lifecycle

**Polska Literatura** is a mobile application for Polish literature enthusiasts, bringing together books, readers and reading communities in one platform.

The application combines a catalog of Polish literature, reading progress tracking, virtual book clubs, real-time discussions and content management tools.

I developed this project from the initial idea to its public release on Google Play, gaining hands-on experience across the entire software development lifecycle — from planning and architecture to implementation, testing, deployment and release.

[![Google Play](https://img.shields.io/badge/Google_Play-View_App-414141?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.polishliterature.app)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white)

## 🚀 Live Application

**[View Polska Literatura on Google Play](https://play.google.com/store/apps/details?id=com.polishliterature.app)**

- **Platform:** Android
- **Project type:** Independent mobile application
- **Status:** Published on Google Play
- **Role:** Application development, architecture, integration, testing and release

## 📱 Application Preview

Screenshots of the published application will be added here.

Planned preview sections:

- Book Catalog
- Reading Rooms
- Real-time Chat
- Reading Progress
- Administration Dashboard

## ✨ Key Features

### 📖 Reading Experience

- Catalog containing thousands of Polish books
- Book details and reading functionality
- Reading progress tracking
- Favorites and personal reading lists

### 👥 Community & Real-time Communication

- Create and join virtual reading clubs (Reading Rooms)
- Participate in book discussions
- Real-time messaging between readers
- Manage reading room participation

### 🔐 User Management

- User authentication
- Personal profiles
- Protected application features
- Access control for different user roles

### 🛠 Administration & Content Management

- Administrative dashboard
- User and content moderation
- Book catalog management
- Reading room management
- Application analytics
- Publisher content management

## 🛠 Technology Stack

| Area | Technologies |
|---|---|
| Mobile Development | React Native, Expo, TypeScript |
| Navigation | Expo Router |
| State Management | Zustand |
| Backend | Python, FastAPI |
| Database | PostgreSQL, Supabase |
| Authentication | Supabase Auth |
| Real-time Communication | Supabase Realtime |
| Analytics | Firebase Analytics |
| Monetization | Google AdMob |
| Infrastructure | VPS, Nginx, HTTPS |
| Android Builds | Expo EAS Build |

## 🏗 Architecture Overview

The application uses a client-server architecture with separate responsibilities for the mobile client, backend services, data storage and external integrations.

```mermaid
flowchart TD
    A["Mobile Application<br/>React Native + Expo + TypeScript"]
    B["Backend API<br/>Python + FastAPI"]
    C[("PostgreSQL<br/>Supabase")]
    D["Supabase Services<br/>Auth + Realtime"]
    E["Firebase Analytics"]
    F["Google AdMob"]

    A -->|"REST API"| B
    B -->|"Data operations"| C
    A <-->|"Authentication & real-time events"| D
    D --- C
    A --> E
    A --> F
```

### Mobile Application

The mobile client is responsible for:

- User interface and navigation
- User interactions and application state
- Authentication flows
- Reading and community features
- Communication with backend services
- Real-time updates

### Backend Services

The backend handles:

- REST API endpoints
- Business logic and data validation
- Administrative operations
- Content management
- Scheduled background tasks
- Integration with external services

### Data & External Services

- **Supabase / PostgreSQL:** relational data storage
- **Supabase Realtime:** real-time communication
- **Firebase Analytics:** application usage analytics
- **Google AdMob:** advertising integration

For additional technical information, see:

- [System Architecture](docs/ARCHITECTURE.md)
- [Technical Overview](docs/TECHNICAL_OVERVIEW.md)

## 🔄 Full Development Lifecycle

One of the most valuable aspects of this project was experiencing the complete lifecycle of a software product.

**1. Concept & Planning**

Defined the application idea, core functionality, user scenarios and product requirements.

**2. Architecture & Technology Selection**

Worked on the overall system structure, frontend/backend separation, data organization and integration of external services.

**3. Development & Integration**

Implemented application features, connected APIs, integrated authentication, real-time functionality and data services.

**4. Testing & Debugging**

Tested user workflows, investigated issues and prepared the application for production use.

**5. Deployment & Release**

Prepared Android production builds, worked with backend deployment and completed the publication process on Google Play.

**6. Product Lifecycle Understanding**

This end-to-end experience helped me understand how software products are designed, built, tested, deployed and supported beyond the development environment.

It also strengthened my ability to consider technical decisions in the context of the entire application rather than individual components.

## ⚙️ Engineering Experience

Through this project, I gained practical experience in:

- Building cross-platform mobile interfaces with React Native
- Working with TypeScript and structured application code
- Managing client-side state with Zustand
- Integrating REST APIs and backend services
- Working with relational databases
- Implementing authentication and real-time features
- Developing administrative functionality
- Integrating analytics and advertising services
- Handling application configuration and production builds
- Preparing a mobile application for public distribution

## 🔐 Security & Data Protection

The application architecture includes:

- Authentication and access control
- Database Row Level Security (RLS)
- Server-side input validation
- API rate limiting
- HTTPS communication
- Environment-based configuration
- GDPR consent management

This public showcase does not contain production credentials, internal infrastructure configuration or personal user data.

## 📦 Release & Distribution

The application was published on Google Play for Android users.

**Google Play:** [Polska Literatura](https://play.google.com/store/apps/details?id=com.polishliterature.app)

The release process included preparing production builds, validating application functionality, configuring required services and completing the publication workflow.

## 👩‍💻 My Role & Key Takeaways

Polska Literatura is an independent project that allowed me to work across multiple areas of software development.

Beyond implementing features, I gained a practical understanding of how frontend, backend, databases, infrastructure and external services work together.

Taking the application from an initial concept to a publicly available product helped me develop stronger problem-solving skills, technical decision-making and a broader understanding of software architecture and product delivery.

The experience reinforced my interest in building useful, user-focused applications and continuing my professional development as a frontend developer.

## 🔒 About This Repository

**This repository is a public project showcase, not the application's source-code repository.**

The main source code is maintained in a private repository to protect the production application, internal configurations and sensitive information.

This showcase is intended to present:

- Product functionality
- Technology stack
- High-level architecture
- Development experience
- Application screenshots
- Public release information

## 📫 Contact

**Aleksandra Korza — Junior Frontend Developer**

- [GitHub](https://github.com/Aleksandra-korza)
- [LinkedIn](https://www.linkedin.com/in/aliaksandra-korza-620147153/)
- [Email](mailto:ksandor.diz@gmail.com)

---

*Built with ❤️ for the Polish Literature Community.*

**From an idea to a real application on Google Play.**