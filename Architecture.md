# FurryFriends Documentation

## 1. System Overview

FurryFriends is a .NET Core 9 application built using Clean Architecture and Domain-Driven Design principles. It's a pet care platform connecting pet owners with pet walkers and daycare providers.

### High-Level Architecture

````mermaid path=docs/architecture/high-level.mmd mode=EDIT
graph TB
    subgraph "Presentation Layer"
        Blazor["Blazor WebAssembly"]
        MAUI[".NET MAUI"]
        API["FastEndpoints API"]
    end

    subgraph "Application Layer"
        UC["Use Cases"]
        CMD["Commands"]
        QRY["Queries"]
        VAL["Validators"]
    end

    subgraph "Domain Layer"
        AGG["Aggregates"]
        ENT["Entities"]
        VO["Value Objects"]
        DS["Domain Services"]
    end

    subgraph "Infrastructure Layer"
        DB[(Database)]
        EXT["External Services"]
        CACHE["Cache"]
        MSG["Message Bus"]
    end

    Blazor --> API
    MAUI --> API
    API --> UC
    UC --> AGG
    UC --> DS
    AGG --> DB
    EXT --> UC
````

## 2. Domain Model

### User Aggregate

````mermaid path=docs/domain/user-aggregate.mmd mode=EDIT
classDiagram
    class User {
        +Guid Id
        +Name name
        +Email email
        +PhoneNumber phoneNumber
        +Address address
        +Photo bioPic
        +List~ServiceOffered~ services
        +Schedule availability
        +Rating rating
        
        +UpdateProfile(ProfileInfo)
        +AddService(ServiceType)
        +UpdateAvailability(Schedule)
    }

    class ServiceOffered {
        +ServiceType type
        +Money hourlyRate
    }

    class Schedule {
        +List~TimeSlot~ slots
    }

    User "1" *-- "1..*" ServiceOffered
    User "1" *-- "1" Schedule
````

## 3. System Context

````mermaid path=docs/context/system-context.mmd mode=EDIT
C4Context
    title System Context diagram for FurryFriends

    Person(owner, "Pet Owner", "Needs pet care services")
    Person(walker, "Pet Walker", "Provides pet care services")

    System_Boundary(app, "FurryFriends") {
        System(core, "Core Application", "Handles business logic")
    }

    System_Ext(payment, "Payment Gateway", "Processes payments")
    System_Ext(notification, "Notification Service", "Sends notifications")
    System_Ext(maps, "Maps Service", "Location services")

    Rel(owner, app, "Books services")
    Rel(walker, app, "Provides services")
    Rel(app, payment, "Processes payments")
    Rel(app, notification, "Sends notifications")
    Rel(app, maps, "Uses location services")
````

## 4. Database Schema (ERD)

````mermaid path=docs/database/erd.mmd mode=EDIT
erDiagram
    USER ||--o{ SERVICE_OFFERED : provides
    USER ||--o{ AVAILABILITY : has
    USER ||--o{ REVIEW : receives
    USER {
        uuid id
        string name
        string email
        string phone
        string address
    }
    SERVICE_OFFERED {
        uuid id
        uuid user_id
        string service_type
        decimal hourly_rate
    }
    AVAILABILITY {
        uuid id
        uuid user_id
        datetime start_time
        datetime end_time
    }
    REVIEW {
        uuid id
        uuid user_id
        int rating
        string comment
    }
````

## 5. Project Structure

```
FurryFriends/
├── src/
│   ├── FurryFriends.Core/           # Domain entities and business logic
│   ├── FurryFriends.Infrastructure/ # External concerns (DB, APIs, etc.)
│   ├── FurryFriends.UseCases/       # Application services and use cases
│   └── FurryFriends.Web/            # API endpoints and web interface
├── tests/
│   ├── FurryFriends.UnitTests/
│   └── FurryFriends.FunctionalTests/
└── docs/
    └── architecture-decisions/      # ADRs for major decisions
```

## 6. Key Technologies

- **Backend**: .NET Core 9
- **Frontend**: Blazor WebAssembly, .NET MAUI
- **API**: FastEndpoints
- **Validation**: FluentValidation
- **Architecture**: Clean Architecture, DDD
- **External Services**: Stripe (payments), Twilio (notifications), Google Maps

## 7. Getting Started

1. Clone the repository
2. Install .NET SDK 9
3. Run database migrations
4. Start the application:
   ```bash
   dotnet run --project src/FurryFriends.Web
   ```

## 8. Key Features

- User management (pet owners and walkers)
- Service booking and scheduling
- Payment processing
- Rating and review system
- Real-time notifications
- Location-based service matching

Would you like me to expand on any particular section or create additional diagrams for specific components?
