# Multi-tenant AI Chat Platform

An ASP.NET Core (.NET 8) backend for **multi-tenant AI customer-support chat**: tenants, users, chat sessions and messages, real-time messaging over **SignalR**, and AI responses from the **OpenAI** API using per-tenant AI configuration.

> Work in progress. Tenant and user management, authentication and chat sessions are implemented; some admin endpoints (tenant update/delete, AI configuration and FAQ management) are not finished.

## Features

- **Authentication**: register, login and refresh tokens with JWT bearer authentication.
- **Multi-tenancy**: tenant entities, tenant plans and subscriptions, and a tenant context service.
- **Chat**: start and read chat sessions, send messages, and exchange messages in real time through the SignalR hub at `/chatHub` (join/leave session, operator join, typing indicators).
- **AI responses**: `OpenAiService` calls the OpenAI API with the tenant's AI configuration, conversation history and a fallback message when AI is disabled.
- **Admin**: manage users and list tenants, AI configuration, FAQ entries and training files.
- **User profile**: read, update and delete the current user.
- CQRS with MediatR, FluentValidation validators, AutoMapper, Serilog logging, Swagger and health checks.

## API overview

| Area | Routes |
|------|--------|
| Auth | `POST /api/v1/auth/register`, `POST /api/v1/auth/login`, `POST /api/v1/auth/refresh-token` |
| Chat | `POST /api/v1/chat/sessions`, `GET /api/v1/chat/sessions/{id}`, `POST /api/v1/chat/messages`, `GET /api/v1/chat/health` |
| Users | `GET /api/v1/users/me`, `PUT /api/v1/users/me`, `DELETE /api/v1/users/me` |
| Admin | `/api/v1/admin/users`, `/api/v1/admin/tenants`, `/api/v1/admin/ai-configuration`, `/api/v1/admin/faqs`, `/api/v1/admin/training-files` |
| Real time | SignalR hub `/chatHub` |
| Health | `GET /health` |

## Architecture

```mermaid
graph LR
    Client[Web / chat client] -->|REST| API[SmartAiChat.API<br/>Carter modules]
    Client <-->|SignalR| Hub[ChatHub]
    API --> App[SmartAiChat.Application<br/>CQRS commands, queries, handlers]
    Hub --> App
    App --> Domain[SmartAiChat.Domain<br/>Tenant, User, ChatSession, ChatMessage, AiConfiguration]
    App --> Infra[SmartAiChat.Infrastructure<br/>OpenAI service, JWT, repositories]
    Infra --> DB[(SQL Server)]
    Infra --> OpenAI[OpenAI API]
```

## Tech stack

| Area | Technology |
|------|------------|
| Runtime | .NET 8, ASP.NET Core |
| Endpoints | Carter |
| Real time | SignalR |
| Data | Entity Framework Core, SQL Server |
| Application | MediatR, FluentValidation, AutoMapper |
| AI | OpenAI API |
| Logging | Serilog |

## Getting started

```bash
git clone https://github.com/mmrzjavv/multitenant-ai-chat-platform.git
cd multitenant-ai-chat-platform
```

Configure these settings with user secrets or environment variables instead of committing real values:

| Setting | Purpose |
|---------|---------|
| `ConnectionStrings:DefaultConnection` | SQL Server connection string |
| `Jwt:Key`, `Jwt:Issuer`, `Jwt:Audience` | JWT signing and validation |

The database is created on startup if it does not exist.

```bash
dotnet run --project SmartAiChat.API
```

Swagger UI is available at `/swagger` in development.

## Project structure

```text
SmartAiChat.sln
SmartAiChat.API/             Carter modules, SignalR hub, service configuration
SmartAiChat.Application/     commands, queries, handlers, validators, DTOs
SmartAiChat.Domain/          entities and interfaces
SmartAiChat.Infrastructure/  OpenAI, JWT and tenant services
SmartAiChat.Persistence/     EF Core DbContext, configurations, migrations
SmartAiChat.Shared/          shared models, constants, enums
SmartAiChat.Tests/           tests
```
