# Signalix — Full Architecture & Development Roadmap

## Overview

Signalix is planned as a modern real-time communication platform inspired by systems like WhatsApp, Discord, Telegram, and Slack.

The project will be:

* Modular
* Docker-based
* Scalable
* Multi-device
* Real-time
* End-to-end encrypted (E2EE)
* Cloud-ready
* Frontend/backend separated

The objective is to begin with a clean MVP architecture and evolve progressively into a production-grade distributed system.

---

# 1. High-Level Architecture

```text
Frontend (Next.js)
        ↓
Backend API Gateway (NestJS)
        ↓
────────────────────────────
Auth Service
Chat Service
WebSocket Gateway
Media Service
Notification Service
────────────────────────────
        ↓
PostgreSQL
Redis
MinIO
```

Later phases may include:

```text
Kafka
Coturn
WebRTC
Prometheus
Grafana
ElasticSearch
Kubernetes
AWS Infrastructure
```

---

# 2. Project Segmentation

## Recommended Repository Structure

```text
signalix/
├── frontend/
├── backend/
├── infrastructure/
├── docs/
├── scripts/
└── docker-compose.yml
```

---

# 3. Frontend Architecture

## Technologies

* Next.js
* TypeScript
* Tailwind CSS
* shadcn/ui
* Zustand
* TanStack Query
* Framer Motion
* WebSockets
* WebRTC (future)

---

## Frontend Structure

```text
frontend/
├── app/
├── components/
├── features/
├── hooks/
├── services/
├── store/
├── types/
├── lib/
└── styles/
```

---

## Feature-Based Organization

```text
features/
├── auth/
├── chat/
├── calls/
├── notifications/
├── settings/
├── profile/
└── media/
```

---

# 4. Backend Architecture

## Technologies

* Node.js
* NestJS
* TypeScript
* WebSockets
* JWT
* Argon2
* PostgreSQL
* Redis
* MinIO

---

## Backend Structure

```text
backend/
├── src/
│   ├── auth/
│   ├── users/
│   ├── chats/
│   ├── messages/
│   ├── websocket/
│   ├── media/
│   ├── notifications/
│   ├── calls/
│   ├── common/
│   └── config/
```

---

# 5. Infrastructure Architecture

## Infrastructure Containers

```text
infrastructure/
├── postgres/
├── pgadmin/
├── redis/
├── minio/
├── nginx/
├── coturn/
├── monitoring/
└── kafka/
```

---

# 6. Docker Infrastructure

## Initial Docker Stack

```text
frontend
backend
postgres
pgadmin
redis
minio
```

---

## Future Docker Stack

```text
nginx
coturn
kafka
prometheus
grafana
elastic
```

---

# 7. Database Design

# Main Database: PostgreSQL

PostgreSQL will be the main relational database.

It will store:

* users
* sessions
* chats
* messages
* metadata
* notifications
* encryption metadata

---

# 8. Database Schema

# USERS

```sql
users
- id (uuid)
- username
- email
- password_hash nullable
- display_name
- avatar_url
- bio
- is_verified
- created_at
- updated_at
```

---

# AUTH PROVIDERS

```sql
auth_providers
- id
- user_id
- provider
- provider_user_id
- provider_email
- created_at
```

Purpose:

Allows:

* Google login
* GitHub login
* Discord login
* Local email/password login

---

# DEVICE SESSIONS

```sql
device_sessions
- id (uuid)
- user_id
- refresh_token_hash
- device_id
- device_name
- device_type
- ip_address
- user_agent
- last_seen
- revoked
- created_at
- expires_at
```

Purpose:

* multi-device support
* session management
* device revocation
* logout specific devices

---

# CHATS

```sql
chats
- id
- type (direct/group)
- title
- created_by
- created_at
```

---

# CHAT PARTICIPANTS

```sql
chat_participants
- chat_id
- user_id
- role
- joined_at
```

---

# MESSAGES

```sql
messages
- id
- chat_id
- sender_id
- message_type
- ciphertext
- reply_to_message_id
- created_at
- edited_at
- deleted_at
```

IMPORTANT:

Messages are encrypted before reaching the server.

The backend stores ciphertext only.

---

# MESSAGE STATUS

```sql
message_status
- message_id
- user_id
- status
- timestamp
```

Purpose:

* sent
* delivered
* read receipts

---

# MEDIA FILES

```sql
media_files
- id
- message_id
- storage_key
- file_name
- mime_type
- size_bytes
- encrypted_key
- created_at
```

Purpose:

Stores media metadata.

Actual files are stored in:

* local filesystem (MVP)
* MinIO
* S3
* Cloudflare R2

---

# USER KEYS

```sql
user_keys
- user_id
- identity_public_key
- signed_prekey
- created_at
- updated_at
```

Purpose:

Stores public encryption keys for E2EE.

Private keys NEVER touch backend servers.

---

# USER PRESENCE

```sql
user_presence
- user_id
- status
- last_seen
- updated_at
```

Purpose:

* online status
* last seen
* presence tracking

---

# PUSH TOKENS

```sql
push_tokens
- user_id
- device_session_id
- provider
- token
- created_at
```

Purpose:

Push notifications.

---

# 9. Database Relationships

## Core Relationships

```text
users
 ├── auth_providers
 ├── device_sessions
 ├── user_keys
 ├── user_presence
 ├── push_tokens
 └── chat_participants

chats
 ├── chat_participants
 └── messages

messages
 ├── message_status
 └── media_files
```

---

# 10. Authentication Architecture

## Authentication Stack

* JWT
* Refresh tokens
* Argon2 password hashing
* Multi-device sessions
* OAuth providers

---

## Login Flow

```text
User Login
    ↓
Backend verifies credentials
    ↓
Generate JWT
    ↓
Generate refresh token
    ↓
Create device session
    ↓
Frontend stores tokens
```

---

## Social Login Flow

```text
Frontend
    ↓
Google OAuth
    ↓
Google returns identity token
    ↓
Backend validates token
    ↓
Create/update local user
    ↓
Generate Signalix JWT
```

---

# 11. WebSocket Architecture

## WebSocket Responsibilities

* real-time messaging
* typing indicators
* online presence
* delivery receipts
* notifications
* signaling for calls

---

## WebSocket Flow

```text
Client connects
    ↓
JWT validation
    ↓
Device session validation
    ↓
User marked online
    ↓
Real-time events begin
```

---

# 12. End-to-End Encryption (E2EE)

## Encryption Flow

```text
Client encrypts message locally
    ↓
Ciphertext sent via WebSocket
    ↓
Backend stores ciphertext
    ↓
Recipient decrypts locally
```

---

## Encryption Technologies

* libsodium
* tweetnacl
* Signal-inspired architecture

---

# 13. Media Architecture

## Initial Storage

```text
uploads/
```

Using Docker volumes.

---

## Future Storage

* MinIO
* AWS S3
* Cloudflare R2

---

## Media Flow

```text
Client encrypts media
    ↓
Upload encrypted blob
    ↓
Backend stores metadata
    ↓
Recipients decrypt locally
```

---

# 14. Redis Responsibilities

Redis will be used for:

* WebSocket scaling
* pub/sub
* online presence
* temporary caching
* typing indicators
* distributed events

---

# 15. MinIO Responsibilities

MinIO will provide:

* object storage
* S3-compatible APIs
* encrypted media storage
* scalable media uploads

---

# 16. Calls & Video Architecture

## Technologies

* WebRTC
* coturn
* WebSockets signaling

---

## Architecture

```text
WebSocket
    ↓
Call signaling
    ↓
WebRTC peer connection
    ↓
Audio/video streams
```

---

## STUN/TURN

Using:

* coturn

Purpose:

* NAT traversal
* relay fallback
* reliable connectivity

---

# 17. Monitoring & Observability

## Future Stack

* Prometheus
* Grafana
* Loki
* ElasticSearch

---

# 18. Deployment Evolution

# Phase 1

Local Docker Compose.

---

# Phase 2

Single VPS deployment.

---

# Phase 3

Cloud deployment.

Potential targets:

* AWS ECS
* Azure Container Apps
* Kubernetes

---

# 19. Development Phases

# PHASE 1 — Foundation

## Objective

Create project structure and local infrastructure.

## Tasks

* Create repositories
* Setup Docker Compose
* Setup PostgreSQL
* Setup pgAdmin
* Setup Redis
* Setup MinIO
* Setup NestJS backend
* Setup Next.js frontend
* Configure environment variables
* Configure shared networking

---

# PHASE 2 — Authentication System

## Objective

Build full authentication architecture.

## Tasks

* User registration
* User login
* Argon2 password hashing
* JWT generation
* Refresh tokens
* Device sessions
* Social login integration
* Protected routes
* WebSocket authentication

---

# PHASE 3 — Chat System

## Objective

Build real-time messaging.

## Tasks

* WebSocket gateway
* Create chats
* Direct messages
* Group chats
* Message persistence
* Message delivery
* Read receipts
* Typing indicators
* Presence system

---

# PHASE 4 — Media System

## Objective

Support encrypted media.

## Tasks

* File uploads
* Media metadata
* Docker volumes
* MinIO integration
* Encrypted uploads
* Media previews
* Image/video rendering

---

# PHASE 5 — End-to-End Encryption

## Objective

Add secure encrypted messaging.

## Tasks

* Public/private keys
* Key exchange
* Message encryption
* Media encryption
* Session management
* Device encryption keys

---

# PHASE 6 — Scalability Improvements

## Objective

Prepare infrastructure for growth.

## Tasks

* Redis pub/sub
* Distributed WebSockets
* Caching
* Queue systems
* Background jobs
* Performance optimization

---

# PHASE 7 — Voice Calls

## Objective

Implement voice calling.

## Tasks

* WebRTC signaling
* Audio calls
* coturn setup
* NAT traversal
* Call management
* Incoming call notifications

---

# PHASE 8 — Video Calls

## Objective

Implement video conferencing.

## Tasks

* Camera streams
* Screen sharing
* Group calls
* Bitrate adaptation
* Video optimization
* SFU integration

---

# PHASE 9 — Cloud & Production

## Objective

Deploy production-grade architecture.

## Tasks

* CI/CD pipelines
* Kubernetes
* AWS infrastructure
* CDN
* Monitoring
* Logging
* Backups
* Auto scaling
* Security hardening

---

# 20. Recommended AI Workflow

## Claude

Use for:

* code generation
* refactoring
* frontend architecture
* backend modules
* TypeScript
* component generation

---

## ChatGPT

Use for:

* architecture planning
* DevOps
* scaling decisions
* infrastructure planning
* roadmap guidance
* database design

---

## Figma AI

Use for:

* design systems
* UI layouts
* user flows
* dashboard concepts
* component exploration

---

# 21. Recommended Development Principles

## Important Rules

* Keep frontend/backend separated
* Use Docker from day 1
* Avoid giant templates
* Build modular features
* Keep infrastructure reproducible
* Use TypeScript everywhere
* Build feature-by-feature
* Prioritize architecture cleanliness
* Avoid premature microservices

---

# 22. Suggested MVP Scope

## MVP Should Include

* Authentication
* Multi-device sessions
* Real-time chat
* Group chats
* Media uploads
* Presence system
* Basic E2EE
* Responsive UI

---

## MVP Should NOT Include Initially

* Large-scale microservices
* Complex AI features
* Massive analytics
* Advanced distributed systems
* Enterprise federation

---

# 23. Long-Term Vision

Potential future capabilities:

* AI assistants
* message translation
* voice transcription
* advanced moderation
* bots
* communities/servers
* stories/status
* cloud sync
* encrypted backups
* federated architecture

---

# 24. Final Recommended Stack

## Frontend

* Next.js
* TypeScript
* Tailwind
* shadcn/ui
* Zustand
* TanStack Query

---

## Backend

* NestJS
* WebSockets
* JWT
* Argon2
* TypeScript

---

## Infrastructure

* Docker Compose
* PostgreSQL
* pgAdmin
* Redis
* MinIO

---

## Future Infrastructure

* Kafka
* coturn
* WebRTC
* Prometheus
* Grafana
* Kubernetes
* AWS ECS/EKS

---

# 25. Final Notes

Signalix should evolve progressively.

The focus should always be:

1. Clean architecture
2. Modularity
3. Security
4. Scalability
5. Developer experience
6. Real-time reliability
7. Maintainability

The project should prioritize stability and architecture quality before adding advanced features.
