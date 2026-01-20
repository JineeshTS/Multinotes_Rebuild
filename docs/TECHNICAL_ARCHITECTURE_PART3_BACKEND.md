# MULTINOTES AI - TECHNICAL ARCHITECTURE DOCUMENT

## PART 3: BACKEND ARCHITECTURE & API DESIGN

**Document Version:** 1.0
**Date:** January 20, 2025
**Classification:** Technical Specification

---

## TABLE OF CONTENTS - PART 3

1. [Backend Overview](#1-backend-overview)
2. [Project Structure](#2-project-structure)
3. [API Architecture](#3-api-architecture)
4. [Service Layer Architecture](#4-service-layer-architecture)
5. [Worker Services](#5-worker-services)
6. [AI Integration Layer](#6-ai-integration-layer)
7. [File Upload & Storage](#7-file-upload--storage)
8. [Error Handling & Logging](#8-error-handling--logging)

---

## 1. BACKEND OVERVIEW

### 1.1 Technology Stack

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        BACKEND TECHNOLOGY STACK                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CORE FRAMEWORK                                                              │
│  ──────────────                                                              │
│  • Node.js 20 LTS              - JavaScript runtime                         │
│  • Express.js 4.x              - Web framework                              │
│  • TypeScript 5.x              - Type safety                                │
│                                                                              │
│  DATABASE & ORM                                                              │
│  ─────────────                                                               │
│  • PostgreSQL 16               - Primary database                           │
│  • Prisma ORM                  - Database toolkit                           │
│  • Redis 7.x                   - Caching & sessions                         │
│                                                                              │
│  AUTHENTICATION                                                              │
│  ──────────────                                                              │
│  • JWT (jsonwebtoken)          - Token-based auth                           │
│  • bcrypt                      - Password hashing                           │
│  • passport.js                 - OAuth strategies                           │
│                                                                              │
│  VALIDATION & SECURITY                                                       │
│  ────────────────────                                                        │
│  • Zod                         - Schema validation                          │
│  • helmet                      - Security headers                           │
│  • cors                        - CORS handling                              │
│  • express-rate-limit          - Rate limiting                              │
│                                                                              │
│  JOB PROCESSING                                                              │
│  ──────────────                                                              │
│  • Bull MQ                     - Redis-based job queue                      │
│  • cron                        - Scheduled tasks                            │
│                                                                              │
│  FILE HANDLING                                                               │
│  ─────────────                                                               │
│  • Multer                      - File uploads                               │
│  • MinIO SDK                   - S3-compatible storage                      │
│  • sharp                       - Image processing                           │
│                                                                              │
│  UTILITIES                                                                   │
│  ─────────                                                                   │
│  • axios                       - HTTP client                                │
│  • uuid                        - ID generation                              │
│  • date-fns                    - Date manipulation                          │
│  • lodash                      - Utility functions                          │
│                                                                              │
│  MONITORING & LOGGING                                                        │
│  ───────────────────                                                         │
│  • winston                     - Logging                                    │
│  • prom-client                 - Prometheus metrics                         │
│  • morgan                      - HTTP request logging                       │
│                                                                              │
│  TESTING                                                                     │
│  ───────                                                                     │
│  • Jest                        - Test framework                             │
│  • Supertest                   - HTTP testing                               │
│  • Faker.js                    - Test data generation                       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         BACKEND ARCHITECTURE                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                              ┌─────────────────┐                            │
│                              │  NGINX/PROXY    │                            │
│                              └────────┬────────┘                            │
│                                       │                                      │
│         ┌─────────────────────────────┼─────────────────────────────┐       │
│         │                             │                             │       │
│         ▼                             ▼                             ▼       │
│  ┌─────────────┐              ┌─────────────┐              ┌─────────────┐ │
│  │    REST     │              │  WebSocket  │              │   Worker    │ │
│  │    API      │              │   Server    │              │  Services   │ │
│  │  (Express)  │              │ (Socket.io) │              │  (BullMQ)   │ │
│  └──────┬──────┘              └──────┬──────┘              └──────┬──────┘ │
│         │                            │                            │        │
│         └────────────────────────────┼────────────────────────────┘        │
│                                      │                                      │
│                                      ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                         MIDDLEWARE LAYER                              │ │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐        │ │
│  │  │  Auth   │ │  Rate   │ │  CORS   │ │ Validate│ │  Error  │        │ │
│  │  │  Guard  │ │  Limit  │ │         │ │         │ │ Handler │        │ │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘        │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                      │                                      │
│                                      ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                         CONTROLLER LAYER                              │ │
│  │  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐            │ │
│  │  │   Auth    │ │   Chat    │ │ Solutions │ │  Library  │            │ │
│  │  │Controller │ │Controller │ │Controller │ │Controller │            │ │
│  │  └───────────┘ └───────────┘ └───────────┘ └───────────┘            │ │
│  │  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐            │ │
│  │  │   User    │ │  Billing  │ │  Upload   │ │   Admin   │            │ │
│  │  │Controller │ │Controller │ │Controller │ │Controller │            │ │
│  │  └───────────┘ └───────────┘ └───────────┘ └───────────┘            │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                      │                                      │
│                                      ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                          SERVICE LAYER                                │ │
│  │  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐            │ │
│  │  │   Auth    │ │   Chat    │ │ Solutions │ │    AI     │            │ │
│  │  │  Service  │ │  Service  │ │  Service  │ │  Service  │            │ │
│  │  └───────────┘ └───────────┘ └───────────┘ └───────────┘            │ │
│  │  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐            │ │
│  │  │   User    │ │  Billing  │ │  Storage  │ │   Email   │            │ │
│  │  │  Service  │ │  Service  │ │  Service  │ │  Service  │            │ │
│  │  └───────────┘ └───────────┘ └───────────┘ └───────────┘            │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                      │                                      │
│         ┌────────────────────────────┼────────────────────────────┐        │
│         │                            │                            │        │
│         ▼                            ▼                            ▼        │
│  ┌─────────────┐              ┌─────────────┐              ┌─────────────┐ │
│  │   Prisma    │              │    Redis    │              │    MinIO    │ │
│  │    ORM      │              │   Client    │              │   Client    │ │
│  └──────┬──────┘              └──────┬──────┘              └──────┬──────┘ │
│         │                            │                            │        │
│         ▼                            ▼                            ▼        │
│  ┌─────────────┐              ┌─────────────┐              ┌─────────────┐ │
│  │ PostgreSQL  │              │    Redis    │              │    MinIO    │ │
│  │  Database   │              │    Cache    │              │   Storage   │ │
│  └─────────────┘              └─────────────┘              └─────────────┘ │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. PROJECT STRUCTURE

### 2.1 Directory Structure

```
backend/
├── dist/                           # Compiled output
├── node_modules/                   # Dependencies
├── prisma/                         # Prisma ORM
│   ├── schema.prisma               # Database schema
│   ├── migrations/                 # Database migrations
│   └── seed.ts                     # Database seeding
│
├── src/
│   ├── app.ts                      # Express app setup
│   ├── server.ts                   # Server entry point
│   │
│   ├── config/                     # Configuration
│   │   ├── index.ts                # Config aggregator
│   │   ├── database.ts             # Database config
│   │   ├── redis.ts                # Redis config
│   │   ├── storage.ts              # MinIO config
│   │   ├── auth.ts                 # Auth config
│   │   ├── ai.ts                   # AI providers config
│   │   └── constants.ts            # App constants
│   │
│   ├── api/                        # API layer
│   │   ├── routes/                 # Route definitions
│   │   │   ├── index.ts            # Route aggregator
│   │   │   ├── auth.routes.ts
│   │   │   ├── chat.routes.ts
│   │   │   ├── solutions.routes.ts
│   │   │   ├── library.routes.ts
│   │   │   ├── users.routes.ts
│   │   │   ├── billing.routes.ts
│   │   │   ├── upload.routes.ts
│   │   │   └── admin.routes.ts
│   │   │
│   │   ├── controllers/            # Route handlers
│   │   │   ├── auth.controller.ts
│   │   │   ├── chat.controller.ts
│   │   │   ├── solutions.controller.ts
│   │   │   ├── library.controller.ts
│   │   │   ├── users.controller.ts
│   │   │   ├── billing.controller.ts
│   │   │   ├── upload.controller.ts
│   │   │   └── admin.controller.ts
│   │   │
│   │   ├── middlewares/            # Express middlewares
│   │   │   ├── auth.middleware.ts
│   │   │   ├── validate.middleware.ts
│   │   │   ├── rate-limit.middleware.ts
│   │   │   ├── upload.middleware.ts
│   │   │   ├── error.middleware.ts
│   │   │   └── logging.middleware.ts
│   │   │
│   │   └── validators/             # Request validators (Zod)
│   │       ├── auth.validator.ts
│   │       ├── chat.validator.ts
│   │       ├── solutions.validator.ts
│   │       ├── users.validator.ts
│   │       └── billing.validator.ts
│   │
│   ├── services/                   # Business logic
│   │   ├── auth.service.ts
│   │   ├── chat.service.ts
│   │   ├── solutions.service.ts
│   │   ├── library.service.ts
│   │   ├── users.service.ts
│   │   ├── billing.service.ts
│   │   ├── storage.service.ts
│   │   ├── email.service.ts
│   │   ├── notification.service.ts
│   │   └── ai/                     # AI services
│   │       ├── index.ts
│   │       ├── openai.service.ts
│   │       ├── anthropic.service.ts
│   │       ├── google.service.ts
│   │       ├── llm-router.service.ts
│   │       └── prompt.service.ts
│   │
│   ├── workers/                    # Background jobs
│   │   ├── index.ts                # Worker registry
│   │   ├── queues/                 # Queue definitions
│   │   │   ├── chat.queue.ts
│   │   │   ├── solution.queue.ts
│   │   │   ├── email.queue.ts
│   │   │   ├── notification.queue.ts
│   │   │   └── cleanup.queue.ts
│   │   │
│   │   └── processors/             # Job processors
│   │       ├── chat.processor.ts
│   │       ├── solution.processor.ts
│   │       ├── email.processor.ts
│   │       ├── notification.processor.ts
│   │       └── cleanup.processor.ts
│   │
│   ├── websocket/                  # WebSocket server
│   │   ├── index.ts                # Socket.io setup
│   │   ├── handlers/               # Event handlers
│   │   │   ├── chat.handler.ts
│   │   │   ├── group.handler.ts
│   │   │   ├── solution.handler.ts
│   │   │   └── presence.handler.ts
│   │   └── middlewares/            # Socket middlewares
│   │       ├── auth.middleware.ts
│   │       └── rate-limit.middleware.ts
│   │
│   ├── lib/                        # Shared libraries
│   │   ├── prisma.ts               # Prisma client
│   │   ├── redis.ts                # Redis client
│   │   ├── minio.ts                # MinIO client
│   │   ├── logger.ts               # Winston logger
│   │   ├── errors.ts               # Custom errors
│   │   └── utils.ts                # Utility functions
│   │
│   ├── types/                      # TypeScript types
│   │   ├── express.d.ts            # Express extensions
│   │   ├── api.types.ts            # API types
│   │   ├── chat.types.ts           # Chat types
│   │   ├── solution.types.ts       # Solution types
│   │   ├── user.types.ts           # User types
│   │   └── ai.types.ts             # AI types
│   │
│   └── utils/                      # Utility functions
│       ├── crypto.ts               # Encryption utilities
│       ├── tokens.ts               # JWT utilities
│       ├── pagination.ts           # Pagination helpers
│       ├── validators.ts           # Validation helpers
│       └── formatters.ts           # Data formatters
│
├── tests/                          # Test files
│   ├── unit/
│   ├── integration/
│   └── fixtures/
│
├── scripts/                        # Utility scripts
│   ├── seed.ts
│   └── migrate.ts
│
├── .env                            # Environment variables
├── .env.example                    # Example env file
├── .eslintrc.json                  # ESLint config
├── .prettierrc                     # Prettier config
├── jest.config.js                  # Jest config
├── tsconfig.json                   # TypeScript config
├── package.json
├── Dockerfile
└── README.md
```

---

## 3. API ARCHITECTURE

### 3.1 RESTful API Design

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           API ENDPOINT STRUCTURE                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  BASE URL: https://api.multinotes.ai/v1                                     │
│                                                                              │
│  ════════════════════════════════════════════════════════════════════════  │
│  AUTHENTICATION                                                              │
│  ════════════════════════════════════════════════════════════════════════  │
│  POST   /auth/register              - Register new user                     │
│  POST   /auth/login                 - Login user                            │
│  POST   /auth/logout                - Logout user                           │
│  POST   /auth/refresh               - Refresh access token                  │
│  POST   /auth/forgot-password       - Request password reset                │
│  POST   /auth/reset-password        - Reset password                        │
│  POST   /auth/verify-email          - Verify email address                  │
│  GET    /auth/me                    - Get current user                      │
│  POST   /auth/oauth/:provider       - OAuth authentication                  │
│                                                                              │
│  ════════════════════════════════════════════════════════════════════════  │
│  CHAT                                                                        │
│  ════════════════════════════════════════════════════════════════════════  │
│  GET    /chat/conversations                    - List conversations         │
│  POST   /chat/conversations                    - Create conversation        │
│  GET    /chat/conversations/:id                - Get conversation           │
│  PATCH  /chat/conversations/:id                - Update conversation        │
│  DELETE /chat/conversations/:id                - Delete conversation        │
│                                                                              │
│  GET    /chat/conversations/:id/messages       - List messages              │
│  POST   /chat/conversations/:id/messages       - Send message               │
│  PATCH  /chat/conversations/:id/messages/:mid  - Edit message               │
│  DELETE /chat/conversations/:id/messages/:mid  - Delete message             │
│  POST   /chat/conversations/:id/messages/:mid/regenerate - Regenerate       │
│                                                                              │
│  POST   /chat/conversations/:id/export         - Export conversation        │
│  POST   /chat/conversations/:id/share          - Share conversation         │
│                                                                              │
│  ════════════════════════════════════════════════════════════════════════  │
│  GROUP CHAT                                                                  │
│  ════════════════════════════════════════════════════════════════════════  │
│  GET    /chat/groups                           - List group chats           │
│  POST   /chat/groups                           - Create group chat          │
│  GET    /chat/groups/:id                       - Get group details          │
│  PATCH  /chat/groups/:id                       - Update group               │
│  DELETE /chat/groups/:id                       - Delete group               │
│                                                                              │
│  GET    /chat/groups/:id/participants          - List participants          │
│  POST   /chat/groups/:id/participants          - Add participant            │
│  DELETE /chat/groups/:id/participants/:pid     - Remove participant         │
│                                                                              │
│  GET    /chat/groups/:id/agents                - List AI agents             │
│  POST   /chat/groups/:id/agents                - Add AI agent               │
│  DELETE /chat/groups/:id/agents/:aid           - Remove AI agent            │
│                                                                              │
│  ════════════════════════════════════════════════════════════════════════  │
│  SOLUTIONS                                                                   │
│  ════════════════════════════════════════════════════════════════════════  │
│  GET    /solutions                             - List solutions             │
│  GET    /solutions/categories                  - List categories            │
│  GET    /solutions/featured                    - Get featured               │
│  GET    /solutions/:slug                       - Get solution details       │
│  GET    /solutions/:slug/reviews               - Get reviews                │
│  POST   /solutions/:slug/reviews               - Add review                 │
│                                                                              │
│  POST   /solutions/:slug/execute               - Execute solution           │
│  GET    /solutions/executions/:id              - Get execution status       │
│  POST   /solutions/executions/:id/cancel       - Cancel execution           │
│  POST   /solutions/executions/:id/regenerate   - Regenerate section         │
│                                                                              │
│  ════════════════════════════════════════════════════════════════════════  │
│  LIBRARY                                                                     │
│  ════════════════════════════════════════════════════════════════════════  │
│  GET    /library                               - Library overview           │
│  GET    /library/conversations                 - All conversations          │
│  GET    /library/outputs                       - All outputs                │
│  GET    /library/outputs/:id                   - Get output details         │
│  DELETE /library/outputs/:id                   - Delete output              │
│  POST   /library/outputs/:id/share             - Share output               │
│  GET    /library/shared                        - Shared with me             │
│                                                                              │
│  ════════════════════════════════════════════════════════════════════════  │
│  USERS                                                                       │
│  ════════════════════════════════════════════════════════════════════════  │
│  GET    /users/profile                         - Get profile                │
│  PATCH  /users/profile                         - Update profile             │
│  PATCH  /users/password                        - Change password            │
│  DELETE /users/account                         - Delete account             │
│  GET    /users/preferences                     - Get preferences            │
│  PATCH  /users/preferences                     - Update preferences         │
│                                                                              │
│  ════════════════════════════════════════════════════════════════════════  │
│  BILLING                                                                     │
│  ════════════════════════════════════════════════════════════════════════  │
│  GET    /billing/subscription                  - Get subscription           │
│  POST   /billing/subscription                  - Create subscription        │
│  PATCH  /billing/subscription                  - Update subscription        │
│  DELETE /billing/subscription                  - Cancel subscription        │
│                                                                              │
│  GET    /billing/wallet                        - Get wallet balance         │
│  POST   /billing/wallet/recharge               - Recharge wallet            │
│  GET    /billing/wallet/transactions           - Transaction history        │
│                                                                              │
│  GET    /billing/invoices                      - List invoices              │
│  GET    /billing/invoices/:id                  - Get invoice                │
│  GET    /billing/invoices/:id/download         - Download invoice           │
│                                                                              │
│  POST   /billing/payment-methods               - Add payment method         │
│  GET    /billing/payment-methods               - List payment methods       │
│  DELETE /billing/payment-methods/:id           - Remove payment method      │
│                                                                              │
│  ════════════════════════════════════════════════════════════════════════  │
│  UPLOAD                                                                      │
│  ════════════════════════════════════════════════════════════════════════  │
│  POST   /upload                                - Upload file                │
│  POST   /upload/multiple                       - Upload multiple files      │
│  GET    /upload/:id                            - Get file info              │
│  DELETE /upload/:id                            - Delete file                │
│  GET    /upload/:id/download                   - Download file              │
│                                                                              │
│  ════════════════════════════════════════════════════════════════════════  │
│  AGENTS (Personas)                                                           │
│  ════════════════════════════════════════════════════════════════════════  │
│  GET    /agents                                - List available agents      │
│  GET    /agents/:id                            - Get agent details          │
│  POST   /agents/custom                         - Create custom agent        │
│  PATCH  /agents/custom/:id                     - Update custom agent        │
│  DELETE /agents/custom/:id                     - Delete custom agent        │
│                                                                              │
│  ════════════════════════════════════════════════════════════════════════  │
│  LLM PROVIDERS                                                               │
│  ════════════════════════════════════════════════════════════════════════  │
│  GET    /llms                                  - List available LLMs        │
│  GET    /llms/:id                              - Get LLM details            │
│  GET    /llms/:id/status                       - Check LLM status           │
│                                                                              │
│  ════════════════════════════════════════════════════════════════════════  │
│  ADMIN (Protected)                                                           │
│  ════════════════════════════════════════════════════════════════════════  │
│  GET    /admin/users                           - List all users             │
│  GET    /admin/users/:id                       - Get user details           │
│  PATCH  /admin/users/:id                       - Update user                │
│  DELETE /admin/users/:id                       - Delete user                │
│                                                                              │
│  GET    /admin/solutions                       - Manage solutions           │
│  POST   /admin/solutions                       - Create solution            │
│  PATCH  /admin/solutions/:id                   - Update solution            │
│  DELETE /admin/solutions/:id                   - Delete solution            │
│                                                                              │
│  GET    /admin/analytics                       - Platform analytics         │
│  GET    /admin/logs                            - System logs                │
│                                                                              │
│  ════════════════════════════════════════════════════════════════════════  │
│  SYSTEM                                                                      │
│  ════════════════════════════════════════════════════════════════════════  │
│  GET    /health                                - Health check               │
│  GET    /health/ready                          - Readiness check            │
│  GET    /health/live                           - Liveness check             │
│  GET    /metrics                               - Prometheus metrics         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 API Response Format

```typescript
// src/types/api.types.ts

// Success Response
interface ApiSuccessResponse<T> {
  success: true;
  data: T;
  meta?: {
    page?: number;
    limit?: number;
    total?: number;
    totalPages?: number;
  };
}

// Error Response
interface ApiErrorResponse {
  success: false;
  error: {
    code: string;
    message: string;
    details?: Record<string, any>;
    stack?: string; // Only in development
  };
}

// Paginated Response
interface PaginatedResponse<T> {
  success: true;
  data: T[];
  meta: {
    page: number;
    limit: number;
    total: number;
    totalPages: number;
    hasNext: boolean;
    hasPrev: boolean;
  };
}

// Example Responses
/*
Success:
{
  "success": true,
  "data": {
    "id": "conv_123",
    "title": "New Conversation",
    "messages": []
  }
}

Paginated:
{
  "success": true,
  "data": [...],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "totalPages": 5,
    "hasNext": true,
    "hasPrev": false
  }
}

Error:
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request body",
    "details": {
      "email": "Invalid email format"
    }
  }
}
*/
```

### 3.3 Route Implementation Example

```typescript
// src/api/routes/chat.routes.ts
import { Router } from 'express';
import { ChatController } from '../controllers/chat.controller';
import { authMiddleware } from '../middlewares/auth.middleware';
import { validateMiddleware } from '../middlewares/validate.middleware';
import { rateLimitMiddleware } from '../middlewares/rate-limit.middleware';
import {
  createConversationSchema,
  sendMessageSchema,
  updateConversationSchema,
} from '../validators/chat.validator';

const router = Router();
const chatController = new ChatController();

// Apply auth middleware to all routes
router.use(authMiddleware);

// Conversations
router.get(
  '/conversations',
  chatController.getConversations
);

router.post(
  '/conversations',
  validateMiddleware(createConversationSchema),
  chatController.createConversation
);

router.get(
  '/conversations/:id',
  chatController.getConversation
);

router.patch(
  '/conversations/:id',
  validateMiddleware(updateConversationSchema),
  chatController.updateConversation
);

router.delete(
  '/conversations/:id',
  chatController.deleteConversation
);

// Messages
router.get(
  '/conversations/:id/messages',
  chatController.getMessages
);

router.post(
  '/conversations/:id/messages',
  rateLimitMiddleware('chat', 30, 60), // 30 requests per minute
  validateMiddleware(sendMessageSchema),
  chatController.sendMessage
);

router.patch(
  '/conversations/:id/messages/:messageId',
  chatController.editMessage
);

router.delete(
  '/conversations/:id/messages/:messageId',
  chatController.deleteMessage
);

router.post(
  '/conversations/:id/messages/:messageId/regenerate',
  rateLimitMiddleware('chat', 10, 60), // 10 regenerations per minute
  chatController.regenerateMessage
);

// Export & Share
router.post(
  '/conversations/:id/export',
  chatController.exportConversation
);

router.post(
  '/conversations/:id/share',
  chatController.shareConversation
);

export default router;
```

### 3.4 Controller Implementation

```typescript
// src/api/controllers/chat.controller.ts
import { Request, Response, NextFunction } from 'express';
import { ChatService } from '../../services/chat.service';
import { AIService } from '../../services/ai';
import { logger } from '../../lib/logger';
import { AppError } from '../../lib/errors';
import type { AuthenticatedRequest } from '../../types/express';

export class ChatController {
  private chatService: ChatService;
  private aiService: AIService;

  constructor() {
    this.chatService = new ChatService();
    this.aiService = new AIService();
  }

  // GET /conversations
  getConversations = async (
    req: AuthenticatedRequest,
    res: Response,
    next: NextFunction
  ) => {
    try {
      const { page = 1, limit = 20, search } = req.query;
      const userId = req.user!.id;

      const result = await this.chatService.getConversations(userId, {
        page: Number(page),
        limit: Number(limit),
        search: search as string,
      });

      res.json({
        success: true,
        data: result.conversations,
        meta: {
          page: result.page,
          limit: result.limit,
          total: result.total,
          totalPages: result.totalPages,
          hasNext: result.page < result.totalPages,
          hasPrev: result.page > 1,
        },
      });
    } catch (error) {
      next(error);
    }
  };

  // POST /conversations
  createConversation = async (
    req: AuthenticatedRequest,
    res: Response,
    next: NextFunction
  ) => {
    try {
      const userId = req.user!.id;
      const { title, llm } = req.body;

      const conversation = await this.chatService.createConversation(userId, {
        title,
        llm,
      });

      res.status(201).json({
        success: true,
        data: conversation,
      });
    } catch (error) {
      next(error);
    }
  };

  // GET /conversations/:id
  getConversation = async (
    req: AuthenticatedRequest,
    res: Response,
    next: NextFunction
  ) => {
    try {
      const { id } = req.params;
      const userId = req.user!.id;

      const conversation = await this.chatService.getConversation(id, userId);

      if (!conversation) {
        throw new AppError('Conversation not found', 404, 'NOT_FOUND');
      }

      res.json({
        success: true,
        data: conversation,
      });
    } catch (error) {
      next(error);
    }
  };

  // POST /conversations/:id/messages
  sendMessage = async (
    req: AuthenticatedRequest,
    res: Response,
    next: NextFunction
  ) => {
    try {
      const { id } = req.params;
      const userId = req.user!.id;
      const { content, llm, files } = req.body;

      // Verify conversation access
      const conversation = await this.chatService.getConversation(id, userId);
      if (!conversation) {
        throw new AppError('Conversation not found', 404, 'NOT_FOUND');
      }

      // Save user message
      const userMessage = await this.chatService.addMessage(id, {
        role: 'user',
        content,
        userId,
        files,
      });

      // Check if streaming is requested
      const streaming = req.query.stream === 'true';

      if (streaming) {
        // Set headers for SSE
        res.setHeader('Content-Type', 'text/event-stream');
        res.setHeader('Cache-Control', 'no-cache');
        res.setHeader('Connection', 'keep-alive');

        // Stream the AI response
        let fullResponse = '';
        await this.aiService.streamCompletion(
          llm || conversation.llm,
          conversation.messages,
          (chunk) => {
            fullResponse += chunk;
            res.write(`data: ${JSON.stringify({ chunk })}\n\n`);
          }
        );

        // Save assistant message
        const assistantMessage = await this.chatService.addMessage(id, {
          role: 'assistant',
          content: fullResponse,
          llm: llm || conversation.llm,
        });

        // Send final event
        res.write(`data: ${JSON.stringify({
          done: true,
          message: assistantMessage
        })}\n\n`);
        res.end();
      } else {
        // Non-streaming response
        const response = await this.aiService.getCompletion(
          llm || conversation.llm,
          conversation.messages
        );

        // Save assistant message
        const assistantMessage = await this.chatService.addMessage(id, {
          role: 'assistant',
          content: response,
          llm: llm || conversation.llm,
        });

        res.json({
          success: true,
          data: {
            userMessage,
            assistantMessage,
          },
        });
      }
    } catch (error) {
      next(error);
    }
  };

  // POST /conversations/:id/messages/:messageId/regenerate
  regenerateMessage = async (
    req: AuthenticatedRequest,
    res: Response,
    next: NextFunction
  ) => {
    try {
      const { id, messageId } = req.params;
      const userId = req.user!.id;
      const { llm } = req.body;

      const conversation = await this.chatService.getConversation(id, userId);
      if (!conversation) {
        throw new AppError('Conversation not found', 404, 'NOT_FOUND');
      }

      // Get messages up to the one being regenerated
      const messageIndex = conversation.messages.findIndex(
        (m) => m.id === messageId
      );
      if (messageIndex === -1) {
        throw new AppError('Message not found', 404, 'NOT_FOUND');
      }

      const messagesUpToRegenerate = conversation.messages.slice(
        0,
        messageIndex
      );

      // Generate new response
      const response = await this.aiService.getCompletion(
        llm || conversation.llm,
        messagesUpToRegenerate
      );

      // Update the message
      const updatedMessage = await this.chatService.updateMessage(messageId, {
        content: response,
        regeneratedAt: new Date(),
      });

      res.json({
        success: true,
        data: updatedMessage,
      });
    } catch (error) {
      next(error);
    }
  };

  // Additional methods...
  updateConversation = async (req: AuthenticatedRequest, res: Response, next: NextFunction) => { /* ... */ };
  deleteConversation = async (req: AuthenticatedRequest, res: Response, next: NextFunction) => { /* ... */ };
  getMessages = async (req: AuthenticatedRequest, res: Response, next: NextFunction) => { /* ... */ };
  editMessage = async (req: AuthenticatedRequest, res: Response, next: NextFunction) => { /* ... */ };
  deleteMessage = async (req: AuthenticatedRequest, res: Response, next: NextFunction) => { /* ... */ };
  exportConversation = async (req: AuthenticatedRequest, res: Response, next: NextFunction) => { /* ... */ };
  shareConversation = async (req: AuthenticatedRequest, res: Response, next: NextFunction) => { /* ... */ };
}
```

---

## 4. SERVICE LAYER ARCHITECTURE

### 4.1 Chat Service

```typescript
// src/services/chat.service.ts
import { prisma } from '../lib/prisma';
import { redis } from '../lib/redis';
import { AppError } from '../lib/errors';
import { logger } from '../lib/logger';
import type {
  Conversation,
  Message,
  CreateConversationInput,
  CreateMessageInput,
  PaginationParams,
} from '../types/chat.types';

export class ChatService {
  private readonly CACHE_TTL = 60 * 5; // 5 minutes

  /**
   * Get paginated conversations for a user
   */
  async getConversations(
    userId: string,
    params: PaginationParams & { search?: string }
  ) {
    const { page = 1, limit = 20, search } = params;
    const skip = (page - 1) * limit;

    const where = {
      userId,
      ...(search && {
        OR: [
          { title: { contains: search, mode: 'insensitive' } },
          { messages: { some: { content: { contains: search, mode: 'insensitive' } } } },
        ],
      }),
    };

    const [conversations, total] = await Promise.all([
      prisma.conversation.findMany({
        where,
        orderBy: { updatedAt: 'desc' },
        skip,
        take: limit,
        include: {
          messages: {
            take: 1,
            orderBy: { createdAt: 'desc' },
          },
          _count: {
            select: { messages: true },
          },
        },
      }),
      prisma.conversation.count({ where }),
    ]);

    return {
      conversations,
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit),
    };
  }

  /**
   * Get a single conversation with messages
   */
  async getConversation(
    conversationId: string,
    userId: string
  ): Promise<Conversation | null> {
    // Try cache first
    const cacheKey = `conversation:${conversationId}`;
    const cached = await redis.get(cacheKey);
    if (cached) {
      const conversation = JSON.parse(cached);
      // Verify ownership
      if (conversation.userId !== userId) {
        return null;
      }
      return conversation;
    }

    const conversation = await prisma.conversation.findFirst({
      where: {
        id: conversationId,
        userId,
      },
      include: {
        messages: {
          orderBy: { createdAt: 'asc' },
          include: {
            files: true,
          },
        },
      },
    });

    if (conversation) {
      // Cache for future requests
      await redis.setex(cacheKey, this.CACHE_TTL, JSON.stringify(conversation));
    }

    return conversation;
  }

  /**
   * Create a new conversation
   */
  async createConversation(
    userId: string,
    input: CreateConversationInput
  ): Promise<Conversation> {
    const conversation = await prisma.conversation.create({
      data: {
        userId,
        title: input.title || 'New Conversation',
        llm: input.llm || 'gpt-4-turbo',
        mode: input.mode || 'solo',
      },
    });

    logger.info('Conversation created', {
      conversationId: conversation.id,
      userId,
    });

    return conversation;
  }

  /**
   * Add a message to a conversation
   */
  async addMessage(
    conversationId: string,
    input: CreateMessageInput
  ): Promise<Message> {
    const message = await prisma.message.create({
      data: {
        conversationId,
        role: input.role,
        content: input.content,
        llm: input.llm,
        userId: input.userId,
        files: input.files
          ? {
              connect: input.files.map((id) => ({ id })),
            }
          : undefined,
      },
      include: {
        files: true,
      },
    });

    // Update conversation's updatedAt
    await prisma.conversation.update({
      where: { id: conversationId },
      data: { updatedAt: new Date() },
    });

    // Invalidate cache
    await redis.del(`conversation:${conversationId}`);

    return message;
  }

  /**
   * Update a message
   */
  async updateMessage(
    messageId: string,
    updates: Partial<Message>
  ): Promise<Message> {
    const message = await prisma.message.update({
      where: { id: messageId },
      data: updates,
      include: {
        files: true,
      },
    });

    // Invalidate cache
    await redis.del(`conversation:${message.conversationId}`);

    return message;
  }

  /**
   * Delete a conversation
   */
  async deleteConversation(
    conversationId: string,
    userId: string
  ): Promise<void> {
    const conversation = await prisma.conversation.findFirst({
      where: { id: conversationId, userId },
    });

    if (!conversation) {
      throw new AppError('Conversation not found', 404, 'NOT_FOUND');
    }

    await prisma.conversation.delete({
      where: { id: conversationId },
    });

    // Invalidate cache
    await redis.del(`conversation:${conversationId}`);

    logger.info('Conversation deleted', { conversationId, userId });
  }

  /**
   * Get conversation context for AI
   */
  async getConversationContext(
    conversationId: string,
    maxTokens: number = 4000
  ): Promise<Array<{ role: string; content: string }>> {
    const messages = await prisma.message.findMany({
      where: { conversationId },
      orderBy: { createdAt: 'desc' },
      select: {
        role: true,
        content: true,
      },
    });

    // Simple token estimation (4 chars ≈ 1 token)
    let tokenCount = 0;
    const context: Array<{ role: string; content: string }> = [];

    for (const message of messages) {
      const messageTokens = Math.ceil(message.content.length / 4);
      if (tokenCount + messageTokens > maxTokens) break;
      context.unshift(message);
      tokenCount += messageTokens;
    }

    return context;
  }
}
```

### 4.2 Solutions Service

```typescript
// src/services/solutions.service.ts
import { prisma } from '../lib/prisma';
import { redis } from '../lib/redis';
import { solutionQueue } from '../workers/queues/solution.queue';
import { AppError } from '../lib/errors';
import { logger } from '../lib/logger';
import type {
  Solution,
  SolutionExecution,
  ExecuteSolutionInput,
} from '../types/solution.types';

export class SolutionsService {
  private readonly CACHE_TTL = 60 * 60; // 1 hour

  /**
   * Get all solutions with filtering
   */
  async getSolutions(params: {
    category?: string;
    search?: string;
    featured?: boolean;
    page?: number;
    limit?: number;
  }) {
    const { category, search, featured, page = 1, limit = 20 } = params;
    const skip = (page - 1) * limit;

    const where = {
      active: true,
      ...(category && { category }),
      ...(featured !== undefined && { featured }),
      ...(search && {
        OR: [
          { name: { contains: search, mode: 'insensitive' } },
          { description: { contains: search, mode: 'insensitive' } },
          { tags: { has: search.toLowerCase() } },
        ],
      }),
    };

    const [solutions, total] = await Promise.all([
      prisma.solution.findMany({
        where,
        orderBy: [{ featured: 'desc' }, { usageCount: 'desc' }],
        skip,
        take: limit,
      }),
      prisma.solution.count({ where }),
    ]);

    return {
      solutions,
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit),
    };
  }

  /**
   * Get solution by slug
   */
  async getSolutionBySlug(slug: string): Promise<Solution | null> {
    const cacheKey = `solution:${slug}`;
    const cached = await redis.get(cacheKey);
    if (cached) {
      return JSON.parse(cached);
    }

    const solution = await prisma.solution.findUnique({
      where: { slug },
      include: {
        agents: true,
        reviews: {
          take: 5,
          orderBy: { createdAt: 'desc' },
          include: {
            user: {
              select: { id: true, name: true, avatar: true },
            },
          },
        },
        _count: {
          select: { reviews: true },
        },
      },
    });

    if (solution) {
      await redis.setex(cacheKey, this.CACHE_TTL, JSON.stringify(solution));
    }

    return solution;
  }

  /**
   * Execute a solution
   */
  async executeSolution(
    userId: string,
    solutionSlug: string,
    input: ExecuteSolutionInput
  ): Promise<SolutionExecution> {
    // Get solution
    const solution = await this.getSolutionBySlug(solutionSlug);
    if (!solution) {
      throw new AppError('Solution not found', 404, 'NOT_FOUND');
    }

    // Check user's wallet balance
    const user = await prisma.user.findUnique({
      where: { id: userId },
      select: { walletBalance: true },
    });

    if (!user || user.walletBalance < solution.price) {
      throw new AppError(
        'Insufficient wallet balance',
        400,
        'INSUFFICIENT_BALANCE'
      );
    }

    // Create execution record
    const execution = await prisma.solutionExecution.create({
      data: {
        userId,
        solutionId: solution.id,
        status: 'pending',
        input: input as any,
        estimatedCost: solution.price,
      },
    });

    // Deduct from wallet (hold)
    await prisma.user.update({
      where: { id: userId },
      data: {
        walletBalance: { decrement: solution.price },
      },
    });

    // Create wallet transaction (pending)
    await prisma.walletTransaction.create({
      data: {
        userId,
        amount: -solution.price,
        type: 'solution_execution',
        status: 'pending',
        referenceId: execution.id,
        description: `Solution: ${solution.name}`,
      },
    });

    // Add to queue for processing
    await solutionQueue.add(
      'execute',
      {
        executionId: execution.id,
        solutionId: solution.id,
        userId,
        input,
      },
      {
        attempts: 3,
        backoff: {
          type: 'exponential',
          delay: 1000,
        },
      }
    );

    logger.info('Solution execution queued', {
      executionId: execution.id,
      solutionSlug,
      userId,
    });

    return execution;
  }

  /**
   * Get execution status
   */
  async getExecutionStatus(
    executionId: string,
    userId: string
  ): Promise<SolutionExecution | null> {
    return prisma.solutionExecution.findFirst({
      where: {
        id: executionId,
        userId,
      },
      include: {
        solution: true,
        output: true,
      },
    });
  }

  /**
   * Cancel execution
   */
  async cancelExecution(
    executionId: string,
    userId: string
  ): Promise<void> {
    const execution = await prisma.solutionExecution.findFirst({
      where: { id: executionId, userId },
    });

    if (!execution) {
      throw new AppError('Execution not found', 404, 'NOT_FOUND');
    }

    if (!['pending', 'processing'].includes(execution.status)) {
      throw new AppError('Cannot cancel this execution', 400, 'INVALID_STATUS');
    }

    // Update execution status
    await prisma.solutionExecution.update({
      where: { id: executionId },
      data: { status: 'cancelled' },
    });

    // Refund wallet
    await prisma.user.update({
      where: { id: userId },
      data: {
        walletBalance: { increment: execution.estimatedCost },
      },
    });

    // Update transaction
    await prisma.walletTransaction.updateMany({
      where: { referenceId: executionId },
      data: { status: 'refunded' },
    });

    logger.info('Solution execution cancelled', { executionId, userId });
  }

  /**
   * Increment solution usage count
   */
  async incrementUsageCount(solutionId: string): Promise<void> {
    await prisma.solution.update({
      where: { id: solutionId },
      data: { usageCount: { increment: 1 } },
    });
  }
}
```

---

## 5. WORKER SERVICES

### 5.1 Queue Configuration

```typescript
// src/workers/queues/solution.queue.ts
import { Queue, Worker, Job } from 'bullmq';
import { redis } from '../../lib/redis';
import { logger } from '../../lib/logger';

// Queue configuration
export const solutionQueue = new Queue('solution-execution', {
  connection: redis,
  defaultJobOptions: {
    removeOnComplete: 100,
    removeOnFail: 50,
    attempts: 3,
    backoff: {
      type: 'exponential',
      delay: 1000,
    },
  },
});

// Event listeners
solutionQueue.on('waiting', (job) => {
  logger.debug(`Job ${job.id} is waiting`);
});

solutionQueue.on('active', (job) => {
  logger.info(`Job ${job.id} has started`);
});

solutionQueue.on('completed', (job) => {
  logger.info(`Job ${job.id} has completed`);
});

solutionQueue.on('failed', (job, err) => {
  logger.error(`Job ${job?.id} has failed`, { error: err.message });
});
```

### 5.2 Solution Processor

```typescript
// src/workers/processors/solution.processor.ts
import { Job, Worker } from 'bullmq';
import { prisma } from '../../lib/prisma';
import { redis } from '../../lib/redis';
import { AIOrchestrator } from '../../services/ai/orchestrator';
import { StorageService } from '../../services/storage.service';
import { NotificationService } from '../../services/notification.service';
import { logger } from '../../lib/logger';
import type { SolutionExecutionJob } from '../../types/worker.types';

export class SolutionProcessor {
  private aiOrchestrator: AIOrchestrator;
  private storageService: StorageService;
  private notificationService: NotificationService;

  constructor() {
    this.aiOrchestrator = new AIOrchestrator();
    this.storageService = new StorageService();
    this.notificationService = new NotificationService();
  }

  /**
   * Create and start the worker
   */
  createWorker() {
    const worker = new Worker<SolutionExecutionJob>(
      'solution-execution',
      async (job) => this.process(job),
      {
        connection: redis,
        concurrency: 4, // Process 4 solutions concurrently
        limiter: {
          max: 10,
          duration: 1000, // 10 jobs per second max
        },
      }
    );

    worker.on('completed', (job) => {
      logger.info(`Solution job ${job.id} completed`);
    });

    worker.on('failed', (job, err) => {
      logger.error(`Solution job ${job?.id} failed`, { error: err.message });
    });

    return worker;
  }

  /**
   * Process a solution execution job
   */
  async process(job: Job<SolutionExecutionJob>) {
    const { executionId, solutionId, userId, input } = job.data;

    try {
      // Update status to processing
      await this.updateExecutionStatus(executionId, 'processing', 0);
      await this.publishProgress(executionId, 'processing', 0, 'Starting execution...');

      // Get solution configuration
      const solution = await prisma.solution.findUnique({
        where: { id: solutionId },
        include: { agents: true },
      });

      if (!solution) {
        throw new Error('Solution not found');
      }

      // Execute each agent in sequence/parallel based on config
      const agentResults: Record<string, any> = {};
      const totalAgents = solution.agents.length;

      for (let i = 0; i < solution.agents.length; i++) {
        const agent = solution.agents[i];
        const progress = Math.round(((i + 1) / totalAgents) * 80); // 0-80% for agents

        await this.publishProgress(
          executionId,
          'processing',
          progress,
          `${agent.name} working...`,
          agent.id
        );

        // Execute agent
        const result = await this.aiOrchestrator.executeAgent(
          agent,
          input,
          agentResults // Previous agent results as context
        );

        agentResults[agent.id] = result;

        // Update agent status
        await this.updateAgentStatus(executionId, agent.id, 'completed', result);
      }

      // Assemble final output
      await this.publishProgress(executionId, 'processing', 85, 'Assembling output...');

      const assembledOutput = await this.aiOrchestrator.assembleOutput(
        solution,
        agentResults
      );

      // Generate PDF/files if needed
      await this.publishProgress(executionId, 'processing', 90, 'Generating documents...');

      const outputFiles = await this.generateOutputFiles(
        solution,
        assembledOutput
      );

      // Save output
      await this.publishProgress(executionId, 'processing', 95, 'Saving output...');

      const output = await prisma.solutionOutput.create({
        data: {
          executionId,
          userId,
          solutionId,
          content: assembledOutput,
          files: outputFiles,
        },
      });

      // Calculate actual cost
      const actualCost = await this.calculateActualCost(executionId);

      // Update execution to completed
      await prisma.solutionExecution.update({
        where: { id: executionId },
        data: {
          status: 'completed',
          completedAt: new Date(),
          actualCost,
          outputId: output.id,
        },
      });

      // Finalize wallet transaction
      await prisma.walletTransaction.updateMany({
        where: { referenceId: executionId },
        data: {
          status: 'completed',
          amount: -actualCost,
        },
      });

      // If actual cost is less, refund the difference
      const execution = await prisma.solutionExecution.findUnique({
        where: { id: executionId },
      });
      if (execution && actualCost < execution.estimatedCost) {
        const refundAmount = execution.estimatedCost - actualCost;
        await prisma.user.update({
          where: { id: userId },
          data: { walletBalance: { increment: refundAmount } },
        });
      }

      // Increment solution usage count
      await prisma.solution.update({
        where: { id: solutionId },
        data: { usageCount: { increment: 1 } },
      });

      // Publish completion
      await this.publishProgress(executionId, 'completed', 100, 'Complete!');

      // Send notification
      await this.notificationService.send(userId, {
        type: 'solution_completed',
        title: 'Solution Complete',
        message: `Your ${solution.name} is ready!`,
        data: { executionId, outputId: output.id },
      });

      return { success: true, outputId: output.id };
    } catch (error) {
      logger.error('Solution execution failed', {
        executionId,
        error: error.message,
      });

      // Update status to failed
      await this.updateExecutionStatus(executionId, 'failed', 0, error.message);
      await this.publishProgress(executionId, 'failed', 0, error.message);

      // Refund wallet
      const execution = await prisma.solutionExecution.findUnique({
        where: { id: executionId },
      });
      if (execution) {
        await prisma.user.update({
          where: { id: userId },
          data: { walletBalance: { increment: execution.estimatedCost } },
        });
        await prisma.walletTransaction.updateMany({
          where: { referenceId: executionId },
          data: { status: 'refunded' },
        });
      }

      // Send failure notification
      await this.notificationService.send(userId, {
        type: 'solution_failed',
        title: 'Solution Failed',
        message: 'We encountered an error. Your wallet has been refunded.',
        data: { executionId },
      });

      throw error;
    }
  }

  /**
   * Update execution status
   */
  private async updateExecutionStatus(
    executionId: string,
    status: string,
    progress: number,
    error?: string
  ) {
    await prisma.solutionExecution.update({
      where: { id: executionId },
      data: { status, progress, error },
    });
  }

  /**
   * Update agent status
   */
  private async updateAgentStatus(
    executionId: string,
    agentId: string,
    status: string,
    result: any
  ) {
    await prisma.agentExecutionLog.upsert({
      where: {
        executionId_agentId: { executionId, agentId },
      },
      create: {
        executionId,
        agentId,
        status,
        result,
      },
      update: {
        status,
        result,
        completedAt: new Date(),
      },
    });
  }

  /**
   * Publish progress to Redis for real-time updates
   */
  private async publishProgress(
    executionId: string,
    status: string,
    progress: number,
    message: string,
    currentAgentId?: string
  ) {
    await redis.publish(
      `solution:${executionId}`,
      JSON.stringify({
        status,
        progress,
        message,
        currentAgentId,
        timestamp: new Date().toISOString(),
      })
    );
  }

  /**
   * Generate output files (PDF, etc.)
   */
  private async generateOutputFiles(
    solution: any,
    content: any
  ): Promise<string[]> {
    // Implementation for PDF generation, etc.
    return [];
  }

  /**
   * Calculate actual AI cost
   */
  private async calculateActualCost(executionId: string): Promise<number> {
    // Calculate based on token usage from agent execution logs
    const logs = await prisma.agentExecutionLog.findMany({
      where: { executionId },
    });

    let totalCost = 0;
    for (const log of logs) {
      // Calculate based on tokens and model pricing
      totalCost += (log.result as any)?.cost || 0;
    }

    return totalCost;
  }
}
```

---

## 6. AI INTEGRATION LAYER

### 6.1 LLM Router Service

```typescript
// src/services/ai/llm-router.service.ts
import { OpenAIService } from './openai.service';
import { AnthropicService } from './anthropic.service';
import { GoogleAIService } from './google.service';
import { AppError } from '../../lib/errors';
import { logger } from '../../lib/logger';
import type { LLMProvider, ChatMessage, CompletionOptions } from '../../types/ai.types';

export class LLMRouterService {
  private providers: Map<LLMProvider, any>;

  constructor() {
    this.providers = new Map();
    this.providers.set('gpt-4-turbo', new OpenAIService('gpt-4-turbo-preview'));
    this.providers.set('gpt-4o', new OpenAIService('gpt-4o'));
    this.providers.set('gpt-3.5-turbo', new OpenAIService('gpt-3.5-turbo'));
    this.providers.set('claude-3-opus', new AnthropicService('claude-3-opus-20240229'));
    this.providers.set('claude-3-sonnet', new AnthropicService('claude-3-sonnet-20240229'));
    this.providers.set('claude-3-haiku', new AnthropicService('claude-3-haiku-20240307'));
    this.providers.set('gemini-pro', new GoogleAIService('gemini-pro'));
    this.providers.set('gemini-1.5-pro', new GoogleAIService('gemini-1.5-pro'));
  }

  /**
   * Get available providers
   */
  getAvailableProviders(): LLMProvider[] {
    return Array.from(this.providers.keys());
  }

  /**
   * Get completion from specified provider
   */
  async getCompletion(
    provider: LLMProvider,
    messages: ChatMessage[],
    options?: CompletionOptions
  ): Promise<string> {
    const service = this.providers.get(provider);
    if (!service) {
      throw new AppError(`Unknown LLM provider: ${provider}`, 400, 'INVALID_PROVIDER');
    }

    try {
      const startTime = Date.now();
      const response = await service.getCompletion(messages, options);
      const duration = Date.now() - startTime;

      logger.info('LLM completion', {
        provider,
        duration,
        messageCount: messages.length,
      });

      return response;
    } catch (error) {
      logger.error('LLM completion failed', {
        provider,
        error: error.message,
      });
      throw error;
    }
  }

  /**
   * Stream completion from specified provider
   */
  async streamCompletion(
    provider: LLMProvider,
    messages: ChatMessage[],
    onChunk: (chunk: string) => void,
    options?: CompletionOptions
  ): Promise<void> {
    const service = this.providers.get(provider);
    if (!service) {
      throw new AppError(`Unknown LLM provider: ${provider}`, 400, 'INVALID_PROVIDER');
    }

    await service.streamCompletion(messages, onChunk, options);
  }

  /**
   * Get completion from multiple providers (for comparison)
   */
  async getMultiCompletion(
    providers: LLMProvider[],
    messages: ChatMessage[],
    options?: CompletionOptions
  ): Promise<Map<LLMProvider, string>> {
    const results = new Map<LLMProvider, string>();

    await Promise.all(
      providers.map(async (provider) => {
        try {
          const response = await this.getCompletion(provider, messages, options);
          results.set(provider, response);
        } catch (error) {
          results.set(provider, `Error: ${error.message}`);
        }
      })
    );

    return results;
  }

  /**
   * Auto-select best provider for task
   */
  async autoSelectProvider(
    taskType: 'chat' | 'analysis' | 'creative' | 'code'
  ): Promise<LLMProvider> {
    // Smart selection based on task type
    const providerMapping: Record<string, LLMProvider> = {
      chat: 'gpt-4-turbo',
      analysis: 'claude-3-opus',
      creative: 'claude-3-sonnet',
      code: 'gpt-4-turbo',
    };

    return providerMapping[taskType] || 'gpt-4-turbo';
  }
}
```

### 6.2 OpenAI Service

```typescript
// src/services/ai/openai.service.ts
import OpenAI from 'openai';
import { config } from '../../config';
import { AppError } from '../../lib/errors';
import type { ChatMessage, CompletionOptions } from '../../types/ai.types';

export class OpenAIService {
  private client: OpenAI;
  private model: string;

  constructor(model: string) {
    this.client = new OpenAI({
      apiKey: config.ai.openai.apiKey,
    });
    this.model = model;
  }

  /**
   * Get completion
   */
  async getCompletion(
    messages: ChatMessage[],
    options?: CompletionOptions
  ): Promise<string> {
    try {
      const response = await this.client.chat.completions.create({
        model: this.model,
        messages: messages.map((m) => ({
          role: m.role as 'user' | 'assistant' | 'system',
          content: m.content,
        })),
        max_tokens: options?.maxTokens || 4096,
        temperature: options?.temperature || 0.7,
        top_p: options?.topP || 1,
        presence_penalty: options?.presencePenalty || 0,
        frequency_penalty: options?.frequencyPenalty || 0,
      });

      return response.choices[0]?.message?.content || '';
    } catch (error: any) {
      if (error.status === 429) {
        throw new AppError('Rate limit exceeded', 429, 'RATE_LIMIT_EXCEEDED');
      }
      throw new AppError(
        `OpenAI error: ${error.message}`,
        500,
        'OPENAI_ERROR'
      );
    }
  }

  /**
   * Stream completion
   */
  async streamCompletion(
    messages: ChatMessage[],
    onChunk: (chunk: string) => void,
    options?: CompletionOptions
  ): Promise<void> {
    try {
      const stream = await this.client.chat.completions.create({
        model: this.model,
        messages: messages.map((m) => ({
          role: m.role as 'user' | 'assistant' | 'system',
          content: m.content,
        })),
        max_tokens: options?.maxTokens || 4096,
        temperature: options?.temperature || 0.7,
        stream: true,
      });

      for await (const chunk of stream) {
        const content = chunk.choices[0]?.delta?.content;
        if (content) {
          onChunk(content);
        }
      }
    } catch (error: any) {
      throw new AppError(
        `OpenAI streaming error: ${error.message}`,
        500,
        'OPENAI_ERROR'
      );
    }
  }

  /**
   * Get embeddings
   */
  async getEmbeddings(texts: string[]): Promise<number[][]> {
    const response = await this.client.embeddings.create({
      model: 'text-embedding-3-small',
      input: texts,
    });

    return response.data.map((d) => d.embedding);
  }
}
```

---

## 7. FILE UPLOAD & STORAGE

### 7.1 Storage Service

```typescript
// src/services/storage.service.ts
import { Client } from 'minio';
import { config } from '../config';
import { logger } from '../lib/logger';
import { AppError } from '../lib/errors';
import { v4 as uuid } from 'uuid';
import path from 'path';
import sharp from 'sharp';

export class StorageService {
  private client: Client;
  private bucket: string;

  constructor() {
    this.client = new Client({
      endPoint: config.storage.endpoint,
      port: config.storage.port,
      useSSL: config.storage.useSSL,
      accessKey: config.storage.accessKey,
      secretKey: config.storage.secretKey,
    });
    this.bucket = config.storage.bucket;
    this.ensureBucket();
  }

  /**
   * Ensure bucket exists
   */
  private async ensureBucket() {
    try {
      const exists = await this.client.bucketExists(this.bucket);
      if (!exists) {
        await this.client.makeBucket(this.bucket);
        logger.info(`Bucket ${this.bucket} created`);
      }
    } catch (error) {
      logger.error('Failed to ensure bucket', { error });
    }
  }

  /**
   * Upload file
   */
  async uploadFile(
    file: Express.Multer.File,
    userId: string,
    options?: {
      folder?: string;
      resize?: { width: number; height: number };
    }
  ): Promise<{
    id: string;
    key: string;
    url: string;
    filename: string;
    mimetype: string;
    size: number;
  }> {
    const fileId = uuid();
    const ext = path.extname(file.originalname);
    const folder = options?.folder || 'uploads';
    const key = `${folder}/${userId}/${fileId}${ext}`;

    let buffer = file.buffer;
    let size = file.size;

    // Process images
    if (file.mimetype.startsWith('image/') && options?.resize) {
      buffer = await sharp(buffer)
        .resize(options.resize.width, options.resize.height, {
          fit: 'inside',
          withoutEnlargement: true,
        })
        .toBuffer();
      size = buffer.length;
    }

    // Upload to MinIO
    await this.client.putObject(this.bucket, key, buffer, size, {
      'Content-Type': file.mimetype,
      'x-amz-meta-original-name': encodeURIComponent(file.originalname),
      'x-amz-meta-user-id': userId,
    });

    // Save to database
    const fileRecord = await prisma.file.create({
      data: {
        id: fileId,
        userId,
        key,
        filename: file.originalname,
        mimetype: file.mimetype,
        size,
      },
    });

    const url = await this.getFileUrl(key);

    logger.info('File uploaded', { fileId, key, userId });

    return {
      id: fileId,
      key,
      url,
      filename: file.originalname,
      mimetype: file.mimetype,
      size,
    };
  }

  /**
   * Get presigned URL for file
   */
  async getFileUrl(key: string, expirySeconds: number = 3600): Promise<string> {
    return this.client.presignedGetObject(this.bucket, key, expirySeconds);
  }

  /**
   * Delete file
   */
  async deleteFile(key: string): Promise<void> {
    await this.client.removeObject(this.bucket, key);
    await prisma.file.deleteMany({ where: { key } });
    logger.info('File deleted', { key });
  }

  /**
   * Get file stream
   */
  async getFileStream(key: string): Promise<NodeJS.ReadableStream> {
    return this.client.getObject(this.bucket, key);
  }
}
```

---

## 8. ERROR HANDLING & LOGGING

### 8.1 Custom Error Classes

```typescript
// src/lib/errors.ts
export class AppError extends Error {
  public statusCode: number;
  public code: string;
  public isOperational: boolean;
  public details?: Record<string, any>;

  constructor(
    message: string,
    statusCode: number = 500,
    code: string = 'INTERNAL_ERROR',
    details?: Record<string, any>
  ) {
    super(message);
    this.statusCode = statusCode;
    this.code = code;
    this.isOperational = true;
    this.details = details;

    Error.captureStackTrace(this, this.constructor);
  }
}

// Common errors
export class ValidationError extends AppError {
  constructor(message: string, details?: Record<string, any>) {
    super(message, 400, 'VALIDATION_ERROR', details);
  }
}

export class AuthenticationError extends AppError {
  constructor(message: string = 'Authentication required') {
    super(message, 401, 'AUTHENTICATION_ERROR');
  }
}

export class AuthorizationError extends AppError {
  constructor(message: string = 'Permission denied') {
    super(message, 403, 'AUTHORIZATION_ERROR');
  }
}

export class NotFoundError extends AppError {
  constructor(resource: string = 'Resource') {
    super(`${resource} not found`, 404, 'NOT_FOUND');
  }
}

export class ConflictError extends AppError {
  constructor(message: string) {
    super(message, 409, 'CONFLICT');
  }
}

export class RateLimitError extends AppError {
  constructor(message: string = 'Too many requests') {
    super(message, 429, 'RATE_LIMIT_EXCEEDED');
  }
}
```

### 8.2 Error Middleware

```typescript
// src/api/middlewares/error.middleware.ts
import { Request, Response, NextFunction } from 'express';
import { AppError } from '../../lib/errors';
import { logger } from '../../lib/logger';
import { config } from '../../config';

export function errorMiddleware(
  error: Error,
  req: Request,
  res: Response,
  next: NextFunction
) {
  // Log the error
  logger.error('Request error', {
    error: error.message,
    stack: error.stack,
    path: req.path,
    method: req.method,
    ip: req.ip,
    userId: (req as any).user?.id,
  });

  // Handle known operational errors
  if (error instanceof AppError) {
    return res.status(error.statusCode).json({
      success: false,
      error: {
        code: error.code,
        message: error.message,
        details: error.details,
        ...(config.env === 'development' && { stack: error.stack }),
      },
    });
  }

  // Handle Prisma errors
  if (error.name === 'PrismaClientKnownRequestError') {
    const prismaError = error as any;
    if (prismaError.code === 'P2002') {
      return res.status(409).json({
        success: false,
        error: {
          code: 'CONFLICT',
          message: 'A record with this value already exists',
        },
      });
    }
    if (prismaError.code === 'P2025') {
      return res.status(404).json({
        success: false,
        error: {
          code: 'NOT_FOUND',
          message: 'Record not found',
        },
      });
    }
  }

  // Handle validation errors (Zod)
  if (error.name === 'ZodError') {
    const zodError = error as any;
    return res.status(400).json({
      success: false,
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Invalid request data',
        details: zodError.errors,
      },
    });
  }

  // Handle JWT errors
  if (error.name === 'JsonWebTokenError') {
    return res.status(401).json({
      success: false,
      error: {
        code: 'INVALID_TOKEN',
        message: 'Invalid authentication token',
      },
    });
  }

  if (error.name === 'TokenExpiredError') {
    return res.status(401).json({
      success: false,
      error: {
        code: 'TOKEN_EXPIRED',
        message: 'Authentication token has expired',
      },
    });
  }

  // Generic error response
  return res.status(500).json({
    success: false,
    error: {
      code: 'INTERNAL_ERROR',
      message: config.env === 'production'
        ? 'An unexpected error occurred'
        : error.message,
      ...(config.env === 'development' && { stack: error.stack }),
    },
  });
}
```

### 8.3 Logger Configuration

```typescript
// src/lib/logger.ts
import winston from 'winston';
import { config } from '../config';

const logFormat = winston.format.combine(
  winston.format.timestamp(),
  winston.format.errors({ stack: true }),
  config.env === 'development'
    ? winston.format.combine(
        winston.format.colorize(),
        winston.format.printf(({ level, message, timestamp, ...meta }) => {
          const metaStr = Object.keys(meta).length
            ? JSON.stringify(meta, null, 2)
            : '';
          return `${timestamp} [${level}]: ${message} ${metaStr}`;
        })
      )
    : winston.format.json()
);

export const logger = winston.createLogger({
  level: config.logLevel || 'info',
  format: logFormat,
  defaultMeta: { service: 'multinotes-api' },
  transports: [
    new winston.transports.Console(),
    // File transports for production
    ...(config.env === 'production'
      ? [
          new winston.transports.File({
            filename: '/var/log/app/backend/error.log',
            level: 'error',
            maxsize: 10485760, // 10MB
            maxFiles: 5,
          }),
          new winston.transports.File({
            filename: '/var/log/app/backend/combined.log',
            maxsize: 10485760,
            maxFiles: 5,
          }),
        ]
      : []),
  ],
});

// Stream for Morgan HTTP logging
export const httpLogStream = {
  write: (message: string) => {
    logger.http(message.trim());
  },
};
```

---

## PART 3 COMPLETE

This completes Part 3 of the Technical Architecture document covering:

1. **Backend Overview** - Technology stack and architecture diagram
2. **Project Structure** - Complete directory structure
3. **API Architecture** - RESTful endpoints and response formats
4. **Service Layer** - Chat and Solutions services
5. **Worker Services** - BullMQ queues and processors
6. **AI Integration** - LLM router and provider services
7. **File Upload & Storage** - MinIO storage service
8. **Error Handling & Logging** - Error classes and middleware

**Next Part:** Database Architecture (Part 4)
