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
    title System Context diagram for FurryFriends Pet Walking App

    Person(petOwner, "Pet Owner", "A person who owns a pet and needs walking services")
    Person(petWalker, "Pet Walker", "A person who provides pet walking services")

    System_Boundary(c1, "FurryFriends App") {
        System_Boundary(presentation, "Presentation Layer") {
            System(webApp, "Web Application", "Blazor WebAssembly frontend")
            System(mobileApp, "Mobile App", ".NET MAUI application")
            System(webApi, "Web API", "FastEndpoints REST API")
        }

        System_Boundary(useCase, "Use Cases Layer") {
            System(commands, "Commands", "Write operations")
            System(queries, "Queries", "Read operations")
            System(handlers, "Handlers", "Business logic processors")
            System(validators, "Validators", "Input validation")
        }

        System_Boundary(core, "Core Domain Layer") {
            System(userAggregate, "User Aggregate", "User management domain")
            System(petWalkerAggregate, "PetWalker Aggregate", "Pet walker management domain")
            System(clientAggregate, "Client Aggregate", "Client management domain")
            System(locationAggregate, "Location Aggregate", "Location management domain")
            System(bookingAggregate, "Booking Aggregate", "Booking management domain")
        }

        System_Boundary(infrastructure, "Infrastructure Layer") {
            System(persistence, "Data Persistence", "Entity Framework Core & SQL Server")
            System(caching, "Caching", "Redis distributed cache")
            System(messaging, "Message Bus", "Azure Service Bus")
            System(storage, "File Storage", "Azure Blob Storage")
        }
    }
     System_Boundary(external, "External Services") {
        System_Ext(stripe, "Stripe", "Payment processing")
        System_Ext(twilio, "Twilio", "SMS notifications")
        System_Ext(sendGrid, "SendGrid", "Email service")
        System_Ext(maps, "Google Maps", "Location services")
    }

    %% Presentation Layer Relations
    Rel(petOwner, webApp, "Uses")
    Rel(petOwner, mobileApp, "Uses")
    Rel(petWalker, webApp, "Uses")
    Rel(petWalker, mobileApp, "Uses")
    Rel(webApp, webApi, "API calls")
    Rel(mobileApp, webApi, "API calls")

    %% Use Cases Layer Relations
    Rel(webApi, commands, "Executes")
    Rel(webApi, queries, "Executes")
    Rel(commands, handlers, "Processed by")
    Rel(queries, handlers, "Processed by")
    Rel(handlers, validators, "Validates using")

    %% Core Domain Layer Relations
    Rel(handlers, userAggregate, "Uses")
    Rel(handlers, petWalkerAggregate, "Uses")
    Rel(handlers, clientAggregate, "Uses")
    Rel(handlers, locationAggregate, "Uses")
    Rel(handlers, bookingAggregate, "Uses")

    %% Infrastructure Layer Relations
    Rel(userAggregate, persistence, "Persisted in")
    Rel(petWalkerAggregate, persistence, "Persisted in")
    Rel(clientAggregate, persistence, "Persisted in")
    Rel(locationAggregate, persistence, "Persisted in")
    Rel(bookingAggregate, persistence, "Persisted in")
    
    %% External Services Relations
    Rel(infrastructure, stripe, "Processes payments")
    Rel(infrastructure, twilio, "Sends SMS")
    Rel(infrastructure, sendGrid, "Sends emails")
    Rel(infrastructure, maps, "Gets location data")

    %% Infrastructure Cross-Cutting
    Rel(persistence, caching, "Caches data")
    Rel(handlers, messaging, "Publishes events")
    Rel(petWalkerAggregate, storage, "Stores files")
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
