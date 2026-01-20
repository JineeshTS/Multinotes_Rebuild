# Multinotes AI - Technical Architecture Document
## Part 4: Database Architecture

**Version:** 1.0
**Last Updated:** January 2026
**Document Type:** Technical Specification

---

## Table of Contents
1. [Database Overview](#1-database-overview)
2. [PostgreSQL Schema Design](#2-postgresql-schema-design)
3. [Prisma ORM Configuration](#3-prisma-orm-configuration)
4. [Complete Data Models](#4-complete-data-models)
5. [Redis Caching Architecture](#5-redis-caching-architecture)
6. [Elasticsearch Configuration](#6-elasticsearch-configuration)
7. [Database Optimization](#7-database-optimization)
8. [Migration Strategy](#8-migration-strategy)
9. [Backup & Recovery](#9-backup--recovery)

---

## 1. Database Overview

### 1.1 Database Stack

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        DATABASE ARCHITECTURE                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐       │
│  │   PostgreSQL 16  │  │    Redis 7.x     │  │ Elasticsearch 8  │       │
│  │                  │  │                  │  │                  │       │
│  │  Primary Store   │  │  Cache Layer     │  │  Search Engine   │       │
│  │  - User Data     │  │  - Sessions      │  │  - Full-text     │       │
│  │  - Chats         │  │  - Rate Limits   │  │  - Vector Search │       │
│  │  - Solutions     │  │  - Job Queues    │  │  - Analytics     │       │
│  │  - Transactions  │  │  - Real-time     │  │  - Logs          │       │
│  │                  │  │                  │  │                  │       │
│  │  Port: 5432      │  │  Port: 6379      │  │  Port: 9200      │       │
│  │  RAM: 8GB        │  │  RAM: 4GB        │  │  RAM: 4GB        │       │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘       │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────┐       │
│  │                      Connection Pooling                       │       │
│  │                      PgBouncer (Port 6432)                   │       │
│  │                      Max Connections: 1000                    │       │
│  └──────────────────────────────────────────────────────────────┘       │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Storage Allocation (2TB Total)

| Database | Allocation | Purpose |
|----------|-----------|---------|
| PostgreSQL | 800 GB | Primary data storage |
| Elasticsearch | 400 GB | Search indices, logs |
| Redis | 50 GB | Cache, queues |
| MinIO | 600 GB | File storage |
| System/Backups | 150 GB | OS, backups, temp |

---

## 2. PostgreSQL Schema Design

### 2.1 Database Configuration

```sql
-- postgresql.conf optimizations for 32GB RAM VPS

# Memory Settings
shared_buffers = 8GB                    # 25% of RAM
effective_cache_size = 24GB             # 75% of RAM
work_mem = 256MB                        # Per-operation memory
maintenance_work_mem = 2GB              # For VACUUM, CREATE INDEX
wal_buffers = 256MB                     # WAL buffer size

# Connection Settings
max_connections = 200                   # Direct connections (PgBouncer handles pooling)
superuser_reserved_connections = 3

# Query Planner
random_page_cost = 1.1                  # SSD optimization
effective_io_concurrency = 200          # SSD optimization
default_statistics_target = 100

# Write-Ahead Log
wal_level = replica
max_wal_size = 4GB
min_wal_size = 1GB
checkpoint_completion_target = 0.9

# Parallel Query
max_worker_processes = 16
max_parallel_workers_per_gather = 4
max_parallel_workers = 16
max_parallel_maintenance_workers = 4

# Logging
log_destination = 'stderr'
logging_collector = on
log_directory = 'pg_log'
log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'
log_min_duration_statement = 1000       # Log queries > 1s
log_checkpoints = on
log_connections = on
log_disconnections = on
log_lock_waits = on

# Autovacuum
autovacuum = on
autovacuum_max_workers = 4
autovacuum_naptime = 30s
autovacuum_vacuum_threshold = 50
autovacuum_analyze_threshold = 50
```

### 2.2 Database Schema Overview

```sql
-- Create database and extensions
CREATE DATABASE multinotes_ai;

\c multinotes_ai;

-- Essential Extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";      -- UUID generation
CREATE EXTENSION IF NOT EXISTS "pgcrypto";       -- Encryption
CREATE EXTENSION IF NOT EXISTS "pg_trgm";        -- Trigram similarity
CREATE EXTENSION IF NOT EXISTS "btree_gin";      -- GIN indexing
CREATE EXTENSION IF NOT EXISTS "pg_stat_statements"; -- Query statistics

-- Create schemas for organization
CREATE SCHEMA auth;          -- Authentication related
CREATE SCHEMA chat;          -- Chat and conversations
CREATE SCHEMA solutions;     -- AI solutions
CREATE SCHEMA library;       -- User library
CREATE SCHEMA billing;       -- Billing and transactions
CREATE SCHEMA analytics;     -- Usage analytics
CREATE SCHEMA system;        -- System tables
```

---

## 3. Prisma ORM Configuration

### 3.1 Prisma Schema File

```prisma
// prisma/schema.prisma

generator client {
  provider        = "prisma-client-js"
  previewFeatures = ["fullTextSearch", "fullTextIndex", "postgresqlExtensions"]
  binaryTargets   = ["native", "linux-musl-openssl-3.0.x"]
}

datasource db {
  provider   = "postgresql"
  url        = env("DATABASE_URL")
  extensions = [uuid_ossp(map: "uuid-ossp"), pgcrypto, pg_trgm]
}

// ============================================================================
// ENUMS
// ============================================================================

enum UserRole {
  USER
  PREMIUM
  ENTERPRISE
  ADMIN
  SUPER_ADMIN
}

enum UserStatus {
  ACTIVE
  INACTIVE
  SUSPENDED
  DELETED
}

enum SubscriptionTier {
  FREE
  STARTER
  PROFESSIONAL
  BUSINESS
  ENTERPRISE
  CUSTOM
}

enum SubscriptionStatus {
  ACTIVE
  PAUSED
  CANCELLED
  EXPIRED
  TRIAL
}

enum ChatType {
  SOLO
  MULTI_LLM
  GROUP
}

enum MessageRole {
  USER
  ASSISTANT
  SYSTEM
}

enum MessageStatus {
  PENDING
  STREAMING
  COMPLETED
  FAILED
  CANCELLED
}

enum LLMProvider {
  OPENAI
  ANTHROPIC
  GOOGLE
  LOCAL
}

enum SolutionStatus {
  DRAFT
  PENDING
  PROCESSING
  COMPLETED
  FAILED
  CANCELLED
}

enum SolutionPriority {
  LOW
  NORMAL
  HIGH
  URGENT
}

enum TransactionType {
  CREDIT
  DEBIT
  REFUND
  ADJUSTMENT
  SUBSCRIPTION
  BONUS
}

enum TransactionStatus {
  PENDING
  COMPLETED
  FAILED
  REFUNDED
}

enum PaymentMethod {
  STRIPE
  PAYPAL
  BANK_TRANSFER
  CRYPTO
  WALLET
}

enum FileType {
  DOCUMENT
  IMAGE
  AUDIO
  VIDEO
  ARCHIVE
  CODE
  OTHER
}

enum NotificationType {
  SYSTEM
  CHAT
  SOLUTION
  BILLING
  SECURITY
  MARKETING
}

// ============================================================================
// USER & AUTHENTICATION MODELS
// ============================================================================

model User {
  id                    String              @id @default(uuid()) @db.Uuid
  email                 String              @unique @db.VarChar(255)
  emailVerified         Boolean             @default(false) @map("email_verified")
  passwordHash          String?             @map("password_hash") @db.VarChar(255)

  // Profile Information
  firstName             String?             @map("first_name") @db.VarChar(100)
  lastName              String?             @map("last_name") @db.VarChar(100)
  displayName           String?             @map("display_name") @db.VarChar(100)
  avatarUrl             String?             @map("avatar_url") @db.VarChar(500)
  bio                   String?             @db.Text
  timezone              String              @default("UTC") @db.VarChar(50)
  language              String              @default("en") @db.VarChar(10)

  // Account Status
  role                  UserRole            @default(USER)
  status                UserStatus          @default(ACTIVE)

  // Security
  twoFactorEnabled      Boolean             @default(false) @map("two_factor_enabled")
  twoFactorSecret       String?             @map("two_factor_secret") @db.VarChar(255)
  lastLoginAt           DateTime?           @map("last_login_at")
  lastLoginIp           String?             @map("last_login_ip") @db.VarChar(45)
  failedLoginAttempts   Int                 @default(0) @map("failed_login_attempts")
  lockedUntil           DateTime?           @map("locked_until")

  // Timestamps
  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")
  deletedAt             DateTime?           @map("deleted_at")

  // Relations
  subscription          Subscription?
  wallet                Wallet?
  sessions              Session[]
  apiKeys               ApiKey[]
  conversations         Conversation[]
  messages              Message[]
  solutionJobs          SolutionJob[]
  libraryItems          LibraryItem[]
  folders               Folder[]
  transactions          Transaction[]
  notifications         Notification[]
  usageRecords          UsageRecord[]
  preferences           UserPreference?
  oauthAccounts         OAuthAccount[]
  teamMemberships       TeamMember[]
  auditLogs             AuditLog[]

  @@index([email])
  @@index([status])
  @@index([role])
  @@index([createdAt])
  @@map("users")
}

model UserPreference {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String              @unique @map("user_id") @db.Uuid

  // Chat Preferences
  defaultLlmProvider    LLMProvider         @default(OPENAI) @map("default_llm_provider")
  defaultModel          String              @default("gpt-4") @map("default_model") @db.VarChar(50)
  streamResponses       Boolean             @default(true) @map("stream_responses")
  saveHistory           Boolean             @default(true) @map("save_history")

  // UI Preferences
  theme                 String              @default("system") @db.VarChar(20)
  sidebarCollapsed      Boolean             @default(false) @map("sidebar_collapsed")
  fontSize              Int                 @default(14) @map("font_size")
  codeTheme             String              @default("github-dark") @map("code_theme") @db.VarChar(50)

  // Notification Preferences
  emailNotifications    Boolean             @default(true) @map("email_notifications")
  pushNotifications     Boolean             @default(true) @map("push_notifications")
  marketingEmails       Boolean             @default(false) @map("marketing_emails")

  // Privacy Settings
  showOnlineStatus      Boolean             @default(true) @map("show_online_status")
  allowDataCollection   Boolean             @default(true) @map("allow_data_collection")

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  user                  User                @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@map("user_preferences")
}

model Session {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String              @map("user_id") @db.Uuid

  token                 String              @unique @db.VarChar(500)
  refreshToken          String?             @unique @map("refresh_token") @db.VarChar(500)

  // Device Information
  userAgent             String?             @map("user_agent") @db.VarChar(500)
  ipAddress             String?             @map("ip_address") @db.VarChar(45)
  deviceType            String?             @map("device_type") @db.VarChar(50)
  deviceName            String?             @map("device_name") @db.VarChar(100)

  // Location (optional)
  country               String?             @db.VarChar(100)
  city                  String?             @db.VarChar(100)

  isValid               Boolean             @default(true) @map("is_valid")
  expiresAt             DateTime            @map("expires_at")
  lastActivityAt        DateTime            @default(now()) @map("last_activity_at")

  createdAt             DateTime            @default(now()) @map("created_at")

  user                  User                @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
  @@index([token])
  @@index([expiresAt])
  @@map("sessions")
}

model OAuthAccount {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String              @map("user_id") @db.Uuid

  provider              String              @db.VarChar(50)  // google, github, etc.
  providerAccountId     String              @map("provider_account_id") @db.VarChar(255)

  accessToken           String?             @map("access_token") @db.Text
  refreshToken          String?             @map("refresh_token") @db.Text
  expiresAt             DateTime?           @map("expires_at")
  tokenType             String?             @map("token_type") @db.VarChar(50)
  scope                 String?             @db.VarChar(500)

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  user                  User                @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
  @@index([userId])
  @@map("oauth_accounts")
}

model ApiKey {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String              @map("user_id") @db.Uuid

  name                  String              @db.VarChar(100)
  keyHash               String              @unique @map("key_hash") @db.VarChar(255)
  keyPrefix             String              @map("key_prefix") @db.VarChar(20)  // First few chars for identification

  permissions           String[]            @default([])
  rateLimit             Int                 @default(1000) @map("rate_limit")  // Requests per hour

  lastUsedAt            DateTime?           @map("last_used_at")
  expiresAt             DateTime?           @map("expires_at")
  isActive              Boolean             @default(true) @map("is_active")

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  user                  User                @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
  @@index([keyHash])
  @@map("api_keys")
}

// ============================================================================
// TEAM & ORGANIZATION MODELS
// ============================================================================

model Team {
  id                    String              @id @default(uuid()) @db.Uuid

  name                  String              @db.VarChar(100)
  slug                  String              @unique @db.VarChar(100)
  description           String?             @db.Text
  logoUrl               String?             @map("logo_url") @db.VarChar(500)

  // Settings
  maxMembers            Int                 @default(10) @map("max_members")
  sharedWallet          Boolean             @default(false) @map("shared_wallet")

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  members               TeamMember[]
  wallet                TeamWallet?
  conversations         Conversation[]
  solutionJobs          SolutionJob[]

  @@index([slug])
  @@map("teams")
}

model TeamMember {
  id                    String              @id @default(uuid()) @db.Uuid
  teamId                String              @map("team_id") @db.Uuid
  userId                String              @map("user_id") @db.Uuid

  role                  String              @default("member") @db.VarChar(50)  // owner, admin, member
  permissions           String[]            @default([])

  joinedAt              DateTime            @default(now()) @map("joined_at")

  team                  Team                @relation(fields: [teamId], references: [id], onDelete: Cascade)
  user                  User                @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([teamId, userId])
  @@index([teamId])
  @@index([userId])
  @@map("team_members")
}

// ============================================================================
// CHAT & CONVERSATION MODELS
// ============================================================================

model Conversation {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String              @map("user_id") @db.Uuid
  teamId                String?             @map("team_id") @db.Uuid

  // Conversation Details
  title                 String              @default("New Conversation") @db.VarChar(255)
  type                  ChatType            @default(SOLO)

  // Configuration
  systemPrompt          String?             @map("system_prompt") @db.Text
  temperature           Float               @default(0.7)
  maxTokens             Int                 @default(4096) @map("max_tokens")

  // Multi-LLM Configuration (for MULTI_LLM type)
  llmConfigs            Json?               @map("llm_configs")  // Array of LLM configurations

  // Group Chat Configuration (for GROUP type)
  groupConfig           Json?               @map("group_config")  // Group settings

  // Metadata
  messageCount          Int                 @default(0) @map("message_count")
  totalTokensUsed       Int                 @default(0) @map("total_tokens_used")
  totalCost             Decimal             @default(0) @db.Decimal(10, 6) @map("total_cost")

  // Status
  isArchived            Boolean             @default(false) @map("is_archived")
  isPinned              Boolean             @default(false) @map("is_pinned")

  lastMessageAt         DateTime?           @map("last_message_at")
  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")
  deletedAt             DateTime?           @map("deleted_at")

  // Relations
  user                  User                @relation(fields: [userId], references: [id], onDelete: Cascade)
  team                  Team?               @relation(fields: [teamId], references: [id], onDelete: SetNull)
  messages              Message[]
  participants          ConversationParticipant[]
  attachments           ConversationAttachment[]
  tags                  ConversationTag[]

  @@index([userId])
  @@index([teamId])
  @@index([type])
  @@index([createdAt])
  @@index([lastMessageAt])
  @@map("conversations")
}

model ConversationParticipant {
  id                    String              @id @default(uuid()) @db.Uuid
  conversationId        String              @map("conversation_id") @db.Uuid

  // Participant can be a user or an AI agent
  userId                String?             @map("user_id") @db.Uuid
  agentId               String?             @map("agent_id") @db.Uuid

  // For AI participants
  llmProvider           LLMProvider?        @map("llm_provider")
  modelId               String?             @map("model_id") @db.VarChar(50)
  displayName           String?             @map("display_name") @db.VarChar(100)
  avatarUrl             String?             @map("avatar_url") @db.VarChar(500)

  role                  String              @default("participant") @db.VarChar(50)  // owner, moderator, participant

  joinedAt              DateTime            @default(now()) @map("joined_at")
  leftAt                DateTime?           @map("left_at")

  conversation          Conversation        @relation(fields: [conversationId], references: [id], onDelete: Cascade)
  agent                 Agent?              @relation(fields: [agentId], references: [id], onDelete: SetNull)

  @@index([conversationId])
  @@index([userId])
  @@index([agentId])
  @@map("conversation_participants")
}

model Message {
  id                    String              @id @default(uuid()) @db.Uuid
  conversationId        String              @map("conversation_id") @db.Uuid
  userId                String?             @map("user_id") @db.Uuid

  // Message Content
  role                  MessageRole
  content               String              @db.Text

  // For AI messages
  llmProvider           LLMProvider?        @map("llm_provider")
  modelId               String?             @map("model_id") @db.VarChar(50)
  agentId               String?             @map("agent_id") @db.Uuid

  // Token Usage
  promptTokens          Int                 @default(0) @map("prompt_tokens")
  completionTokens      Int                 @default(0) @map("completion_tokens")
  totalTokens           Int                 @default(0) @map("total_tokens")
  cost                  Decimal             @default(0) @db.Decimal(10, 6)

  // Message Metadata
  status                MessageStatus       @default(COMPLETED)
  parentMessageId       String?             @map("parent_message_id") @db.Uuid

  // Feedback
  rating                Int?                // 1-5 star rating
  feedback              String?             @db.Text

  // Timestamps
  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")
  deletedAt             DateTime?           @map("deleted_at")

  // Relations
  conversation          Conversation        @relation(fields: [conversationId], references: [id], onDelete: Cascade)
  user                  User?               @relation(fields: [userId], references: [id], onDelete: SetNull)
  agent                 Agent?              @relation(fields: [agentId], references: [id], onDelete: SetNull)
  parentMessage         Message?            @relation("MessageReplies", fields: [parentMessageId], references: [id])
  replies               Message[]           @relation("MessageReplies")
  attachments           MessageAttachment[]

  @@index([conversationId])
  @@index([userId])
  @@index([createdAt])
  @@index([role])
  @@map("messages")
}

model MessageAttachment {
  id                    String              @id @default(uuid()) @db.Uuid
  messageId             String              @map("message_id") @db.Uuid

  fileName              String              @map("file_name") @db.VarChar(255)
  fileType              FileType            @map("file_type")
  mimeType              String              @map("mime_type") @db.VarChar(100)
  fileSize              Int                 @map("file_size")  // bytes

  storageKey            String              @map("storage_key") @db.VarChar(500)  // MinIO key
  url                   String?             @db.VarChar(1000)

  // For processed content
  extractedText         String?             @map("extracted_text") @db.Text
  metadata              Json?

  createdAt             DateTime            @default(now()) @map("created_at")

  message               Message             @relation(fields: [messageId], references: [id], onDelete: Cascade)

  @@index([messageId])
  @@map("message_attachments")
}

model ConversationAttachment {
  id                    String              @id @default(uuid()) @db.Uuid
  conversationId        String              @map("conversation_id") @db.Uuid

  fileName              String              @map("file_name") @db.VarChar(255)
  fileType              FileType            @map("file_type")
  mimeType              String              @map("mime_type") @db.VarChar(100)
  fileSize              Int                 @map("file_size")

  storageKey            String              @map("storage_key") @db.VarChar(500)
  url                   String?             @db.VarChar(1000)

  createdAt             DateTime            @default(now()) @map("created_at")

  conversation          Conversation        @relation(fields: [conversationId], references: [id], onDelete: Cascade)

  @@index([conversationId])
  @@map("conversation_attachments")
}

model ConversationTag {
  id                    String              @id @default(uuid()) @db.Uuid
  conversationId        String              @map("conversation_id") @db.Uuid
  tagId                 String              @map("tag_id") @db.Uuid

  conversation          Conversation        @relation(fields: [conversationId], references: [id], onDelete: Cascade)
  tag                   Tag                 @relation(fields: [tagId], references: [id], onDelete: Cascade)

  @@unique([conversationId, tagId])
  @@map("conversation_tags")
}

model Tag {
  id                    String              @id @default(uuid()) @db.Uuid
  name                  String              @db.VarChar(50)
  color                 String              @default("#6366f1") @db.VarChar(7)

  createdAt             DateTime            @default(now()) @map("created_at")

  conversationTags      ConversationTag[]
  libraryItemTags       LibraryItemTag[]

  @@unique([name])
  @@map("tags")
}

// ============================================================================
// AGENT & AI SOLUTION MODELS
// ============================================================================

model Agent {
  id                    String              @id @default(uuid()) @db.Uuid

  // Agent Identity
  name                  String              @db.VarChar(100)
  slug                  String              @unique @db.VarChar(100)
  description           String              @db.Text
  avatarUrl             String?             @map("avatar_url") @db.VarChar(500)

  // Agent Configuration
  llmProvider           LLMProvider         @default(OPENAI) @map("llm_provider")
  modelId               String              @map("model_id") @db.VarChar(50)
  systemPrompt          String              @map("system_prompt") @db.Text
  temperature           Float               @default(0.7)
  maxTokens             Int                 @default(4096) @map("max_tokens")

  // Capabilities
  capabilities          String[]            @default([])  // e.g., ["code", "analysis", "writing"]
  tools                 Json?               // Available tools/functions

  // Pricing
  costPerToken          Decimal             @default(0) @db.Decimal(10, 8) @map("cost_per_token")

  // Status
  isActive              Boolean             @default(true) @map("is_active")
  isPublic              Boolean             @default(true) @map("is_public")

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  // Relations
  solutionAgents        SolutionAgent[]
  participants          ConversationParticipant[]
  messages              Message[]

  @@index([slug])
  @@index([llmProvider])
  @@map("agents")
}

model Solution {
  id                    String              @id @default(uuid()) @db.Uuid

  // Solution Identity
  name                  String              @db.VarChar(100)
  slug                  String              @unique @db.VarChar(100)
  description           String              @db.Text
  shortDescription      String              @map("short_description") @db.VarChar(255)

  // Categorization
  category              String              @db.VarChar(50)  // e.g., "content", "development", "business"
  subcategory           String?             @db.VarChar(50)
  tags                  String[]            @default([])

  // Visual
  iconUrl               String?             @map("icon_url") @db.VarChar(500)
  coverImageUrl         String?             @map("cover_image_url") @db.VarChar(500)
  color                 String              @default("#6366f1") @db.VarChar(7)

  // Configuration
  inputSchema           Json                @map("input_schema")   // JSON Schema for inputs
  outputSchema          Json?               @map("output_schema")  // Expected output structure
  defaultConfig         Json?               @map("default_config") // Default configuration

  // Pricing
  pricingModel          String              @default("per_use") @map("pricing_model") @db.VarChar(50)
  basePrice             Decimal             @default(0) @db.Decimal(10, 4) @map("base_price")
  pricePerUnit          Decimal             @default(0) @db.Decimal(10, 6) @map("price_per_unit")
  unitType              String              @default("token") @map("unit_type") @db.VarChar(50)

  // Limits
  minTier               SubscriptionTier    @default(FREE) @map("min_tier")
  dailyLimit            Int?                @map("daily_limit")
  monthlyLimit          Int?                @map("monthly_limit")

  // Stats
  totalUsageCount       Int                 @default(0) @map("total_usage_count")
  averageRating         Float               @default(0) @map("average_rating")
  ratingCount           Int                 @default(0) @map("rating_count")

  // Status
  isActive              Boolean             @default(true) @map("is_active")
  isFeatured            Boolean             @default(false) @map("is_featured")

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  // Relations
  solutionAgents        SolutionAgent[]
  solutionJobs          SolutionJob[]
  promptTemplates       PromptTemplate[]

  @@index([slug])
  @@index([category])
  @@index([minTier])
  @@index([isActive])
  @@map("solutions")
}

model SolutionAgent {
  id                    String              @id @default(uuid()) @db.Uuid
  solutionId            String              @map("solution_id") @db.Uuid
  agentId               String              @map("agent_id") @db.Uuid

  // Execution order in the pipeline
  executionOrder        Int                 @default(0) @map("execution_order")

  // Agent-specific config for this solution
  config                Json?

  // Conditions for running this agent
  conditions            Json?               // When to run this agent

  solution              Solution            @relation(fields: [solutionId], references: [id], onDelete: Cascade)
  agent                 Agent               @relation(fields: [agentId], references: [id], onDelete: Cascade)

  @@unique([solutionId, agentId])
  @@index([solutionId])
  @@index([agentId])
  @@map("solution_agents")
}

model SolutionJob {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String              @map("user_id") @db.Uuid
  teamId                String?             @map("team_id") @db.Uuid
  solutionId            String              @map("solution_id") @db.Uuid

  // Job Configuration
  input                 Json                // User input based on solution's inputSchema
  config                Json?               // Job-specific configuration

  // Status Tracking
  status                SolutionStatus      @default(PENDING)
  priority              SolutionPriority    @default(NORMAL)
  progress              Int                 @default(0)  // 0-100

  // Execution Details
  currentStep           String?             @map("current_step") @db.VarChar(100)
  totalSteps            Int                 @default(0) @map("total_steps")
  completedSteps        Int                 @default(0) @map("completed_steps")

  // Results
  output                Json?               // Final output
  artifacts             Json?               // Generated files, data, etc.

  // Error Handling
  errorMessage          String?             @map("error_message") @db.Text
  errorCode             String?             @map("error_code") @db.VarChar(50)
  retryCount            Int                 @default(0) @map("retry_count")
  maxRetries            Int                 @default(3) @map("max_retries")

  // Resource Usage
  totalTokensUsed       Int                 @default(0) @map("total_tokens_used")
  totalCost             Decimal             @default(0) @db.Decimal(10, 4) @map("total_cost")
  executionTimeMs       Int?                @map("execution_time_ms")

  // Metadata
  metadata              Json?

  // Timestamps
  startedAt             DateTime?           @map("started_at")
  completedAt           DateTime?           @map("completed_at")
  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  // Relations
  user                  User                @relation(fields: [userId], references: [id], onDelete: Cascade)
  team                  Team?               @relation(fields: [teamId], references: [id], onDelete: SetNull)
  solution              Solution            @relation(fields: [solutionId], references: [id], onDelete: Cascade)
  steps                 SolutionJobStep[]
  transaction           Transaction?

  @@index([userId])
  @@index([teamId])
  @@index([solutionId])
  @@index([status])
  @@index([createdAt])
  @@map("solution_jobs")
}

model SolutionJobStep {
  id                    String              @id @default(uuid()) @db.Uuid
  jobId                 String              @map("job_id") @db.Uuid

  stepNumber            Int                 @map("step_number")
  name                  String              @db.VarChar(100)
  description           String?             @db.VarChar(255)

  status                SolutionStatus      @default(PENDING)

  input                 Json?
  output                Json?

  tokensUsed            Int                 @default(0) @map("tokens_used")
  cost                  Decimal             @default(0) @db.Decimal(10, 6)
  executionTimeMs       Int?                @map("execution_time_ms")

  errorMessage          String?             @map("error_message") @db.Text

  startedAt             DateTime?           @map("started_at")
  completedAt           DateTime?           @map("completed_at")
  createdAt             DateTime            @default(now()) @map("created_at")

  job                   SolutionJob         @relation(fields: [jobId], references: [id], onDelete: Cascade)

  @@unique([jobId, stepNumber])
  @@index([jobId])
  @@map("solution_job_steps")
}

// ============================================================================
// PROMPT ENGINEERING MODELS
// ============================================================================

model PromptTemplate {
  id                    String              @id @default(uuid()) @db.Uuid
  solutionId            String?             @map("solution_id") @db.Uuid

  name                  String              @db.VarChar(100)
  description           String?             @db.Text

  // Template Content
  template              String              @db.Text
  variables             Json?               // Variable definitions

  // Configuration
  llmProvider           LLMProvider?        @map("llm_provider")
  modelId               String?             @map("model_id") @db.VarChar(50)
  temperature           Float?
  maxTokens             Int?                @map("max_tokens")

  // Versioning
  version               Int                 @default(1)
  isLatest              Boolean             @default(true) @map("is_latest")

  // Stats
  usageCount            Int                 @default(0) @map("usage_count")
  averageRating         Float               @default(0) @map("average_rating")

  isActive              Boolean             @default(true) @map("is_active")

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  solution              Solution?           @relation(fields: [solutionId], references: [id], onDelete: SetNull)

  @@index([solutionId])
  @@index([name])
  @@map("prompt_templates")
}

// ============================================================================
// LIBRARY MODELS
// ============================================================================

model Folder {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String              @map("user_id") @db.Uuid
  parentId              String?             @map("parent_id") @db.Uuid

  name                  String              @db.VarChar(100)
  color                 String              @default("#6366f1") @db.VarChar(7)
  icon                  String?             @db.VarChar(50)

  // Hierarchy
  path                  String              @db.VarChar(1000)  // e.g., "/root/subfolder/current"
  depth                 Int                 @default(0)

  itemCount             Int                 @default(0) @map("item_count")

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  user                  User                @relation(fields: [userId], references: [id], onDelete: Cascade)
  parent                Folder?             @relation("FolderHierarchy", fields: [parentId], references: [id])
  children              Folder[]            @relation("FolderHierarchy")
  libraryItems          LibraryItem[]

  @@index([userId])
  @@index([parentId])
  @@index([path])
  @@map("folders")
}

model LibraryItem {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String              @map("user_id") @db.Uuid
  folderId              String?             @map("folder_id") @db.Uuid

  // Item Content
  title                 String              @db.VarChar(255)
  content               String              @db.Text
  contentType           String              @default("text") @map("content_type") @db.VarChar(50)

  // Source Information
  sourceType            String              @map("source_type") @db.VarChar(50)  // chat, solution, upload, manual
  sourceId              String?             @map("source_id") @db.Uuid

  // Metadata
  metadata              Json?
  wordCount             Int                 @default(0) @map("word_count")

  // Status
  isFavorite            Boolean             @default(false) @map("is_favorite")
  isArchived            Boolean             @default(false) @map("is_archived")

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")
  deletedAt             DateTime?           @map("deleted_at")

  user                  User                @relation(fields: [userId], references: [id], onDelete: Cascade)
  folder                Folder?             @relation(fields: [folderId], references: [id], onDelete: SetNull)
  tags                  LibraryItemTag[]
  files                 LibraryFile[]

  @@index([userId])
  @@index([folderId])
  @@index([sourceType])
  @@index([createdAt])
  @@map("library_items")
}

model LibraryItemTag {
  id                    String              @id @default(uuid()) @db.Uuid
  libraryItemId         String              @map("library_item_id") @db.Uuid
  tagId                 String              @map("tag_id") @db.Uuid

  libraryItem           LibraryItem         @relation(fields: [libraryItemId], references: [id], onDelete: Cascade)
  tag                   Tag                 @relation(fields: [tagId], references: [id], onDelete: Cascade)

  @@unique([libraryItemId, tagId])
  @@map("library_item_tags")
}

model LibraryFile {
  id                    String              @id @default(uuid()) @db.Uuid
  libraryItemId         String              @map("library_item_id") @db.Uuid

  fileName              String              @map("file_name") @db.VarChar(255)
  fileType              FileType            @map("file_type")
  mimeType              String              @map("mime_type") @db.VarChar(100)
  fileSize              Int                 @map("file_size")

  storageKey            String              @map("storage_key") @db.VarChar(500)
  url                   String?             @db.VarChar(1000)

  createdAt             DateTime            @default(now()) @map("created_at")

  libraryItem           LibraryItem         @relation(fields: [libraryItemId], references: [id], onDelete: Cascade)

  @@index([libraryItemId])
  @@map("library_files")
}

// ============================================================================
// BILLING & SUBSCRIPTION MODELS
// ============================================================================

model Subscription {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String              @unique @map("user_id") @db.Uuid

  tier                  SubscriptionTier    @default(FREE)
  status                SubscriptionStatus  @default(ACTIVE)

  // External IDs
  stripeCustomerId      String?             @unique @map("stripe_customer_id") @db.VarChar(100)
  stripeSubscriptionId  String?             @unique @map("stripe_subscription_id") @db.VarChar(100)

  // Billing Cycle
  currentPeriodStart    DateTime?           @map("current_period_start")
  currentPeriodEnd      DateTime?           @map("current_period_end")

  // Trial
  trialStart            DateTime?           @map("trial_start")
  trialEnd              DateTime?           @map("trial_end")

  // Cancellation
  cancelAtPeriodEnd     Boolean             @default(false) @map("cancel_at_period_end")
  cancelledAt           DateTime?           @map("cancelled_at")

  // Usage Limits
  monthlyTokenLimit     Int                 @default(100000) @map("monthly_token_limit")
  monthlyTokensUsed     Int                 @default(0) @map("monthly_tokens_used")

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  user                  User                @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([tier])
  @@index([status])
  @@map("subscriptions")
}

model Wallet {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String              @unique @map("user_id") @db.Uuid

  balance               Decimal             @default(0) @db.Decimal(12, 4)
  currency              String              @default("USD") @db.VarChar(3)

  // Bonus balance (from referrals, promotions, etc.)
  bonusBalance          Decimal             @default(0) @db.Decimal(12, 4) @map("bonus_balance")

  // Lifetime stats
  totalDeposited        Decimal             @default(0) @db.Decimal(12, 4) @map("total_deposited")
  totalSpent            Decimal             @default(0) @db.Decimal(12, 4) @map("total_spent")

  // Low balance alert
  lowBalanceThreshold   Decimal             @default(10) @db.Decimal(12, 4) @map("low_balance_threshold")
  lowBalanceAlert       Boolean             @default(true) @map("low_balance_alert")

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  user                  User                @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@map("wallets")
}

model TeamWallet {
  id                    String              @id @default(uuid()) @db.Uuid
  teamId                String              @unique @map("team_id") @db.Uuid

  balance               Decimal             @default(0) @db.Decimal(12, 4)
  currency              String              @default("USD") @db.VarChar(3)

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  team                  Team                @relation(fields: [teamId], references: [id], onDelete: Cascade)

  @@map("team_wallets")
}

model Transaction {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String              @map("user_id") @db.Uuid
  solutionJobId         String?             @unique @map("solution_job_id") @db.Uuid

  type                  TransactionType
  status                TransactionStatus   @default(PENDING)

  amount                Decimal             @db.Decimal(12, 4)
  currency              String              @default("USD") @db.VarChar(3)

  // For deposits
  paymentMethod         PaymentMethod?      @map("payment_method")
  paymentIntentId       String?             @map("payment_intent_id") @db.VarChar(100)

  // Balance tracking
  balanceBefore         Decimal?            @db.Decimal(12, 4) @map("balance_before")
  balanceAfter          Decimal?            @db.Decimal(12, 4) @map("balance_after")

  description           String?             @db.VarChar(255)
  metadata              Json?

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  user                  User                @relation(fields: [userId], references: [id], onDelete: Cascade)
  solutionJob           SolutionJob?        @relation(fields: [solutionJobId], references: [id], onDelete: SetNull)

  @@index([userId])
  @@index([type])
  @@index([status])
  @@index([createdAt])
  @@map("transactions")
}

// ============================================================================
// USAGE & ANALYTICS MODELS
// ============================================================================

model UsageRecord {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String              @map("user_id") @db.Uuid

  // What was used
  resourceType          String              @map("resource_type") @db.VarChar(50)  // chat, solution, api
  resourceId            String?             @map("resource_id") @db.Uuid

  // Usage details
  llmProvider           LLMProvider?        @map("llm_provider")
  modelId               String?             @map("model_id") @db.VarChar(50)

  promptTokens          Int                 @default(0) @map("prompt_tokens")
  completionTokens      Int                 @default(0) @map("completion_tokens")
  totalTokens           Int                 @default(0) @map("total_tokens")

  cost                  Decimal             @default(0) @db.Decimal(10, 6)

  // Request details
  requestDurationMs     Int?                @map("request_duration_ms")

  createdAt             DateTime            @default(now()) @map("created_at")

  user                  User                @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
  @@index([resourceType])
  @@index([createdAt])
  @@index([llmProvider])
  @@map("usage_records")
}

model DailyUsageStats {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String              @map("user_id") @db.Uuid
  date                  DateTime            @db.Date

  // Aggregated stats
  totalRequests         Int                 @default(0) @map("total_requests")
  totalTokens           Int                 @default(0) @map("total_tokens")
  totalCost             Decimal             @default(0) @db.Decimal(10, 4) @map("total_cost")

  // Breakdown by type
  chatRequests          Int                 @default(0) @map("chat_requests")
  solutionRequests      Int                 @default(0) @map("solution_requests")
  apiRequests           Int                 @default(0) @map("api_requests")

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  @@unique([userId, date])
  @@index([userId])
  @@index([date])
  @@map("daily_usage_stats")
}

// ============================================================================
// NOTIFICATION MODELS
// ============================================================================

model Notification {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String              @map("user_id") @db.Uuid

  type                  NotificationType
  title                 String              @db.VarChar(255)
  message               String              @db.Text

  // Action
  actionUrl             String?             @map("action_url") @db.VarChar(500)
  actionLabel           String?             @map("action_label") @db.VarChar(50)

  // Status
  isRead                Boolean             @default(false) @map("is_read")
  readAt                DateTime?           @map("read_at")

  // Metadata
  metadata              Json?

  expiresAt             DateTime?           @map("expires_at")
  createdAt             DateTime            @default(now()) @map("created_at")

  user                  User                @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
  @@index([isRead])
  @@index([type])
  @@index([createdAt])
  @@map("notifications")
}

// ============================================================================
// SYSTEM & AUDIT MODELS
// ============================================================================

model AuditLog {
  id                    String              @id @default(uuid()) @db.Uuid
  userId                String?             @map("user_id") @db.Uuid

  action                String              @db.VarChar(100)  // e.g., "user.login", "solution.created"
  entityType            String?             @map("entity_type") @db.VarChar(50)
  entityId              String?             @map("entity_id") @db.Uuid

  // Change details
  previousValue         Json?               @map("previous_value")
  newValue              Json?               @map("new_value")

  // Request context
  ipAddress             String?             @map("ip_address") @db.VarChar(45)
  userAgent             String?             @map("user_agent") @db.VarChar(500)

  metadata              Json?

  createdAt             DateTime            @default(now()) @map("created_at")

  user                  User?               @relation(fields: [userId], references: [id], onDelete: SetNull)

  @@index([userId])
  @@index([action])
  @@index([entityType, entityId])
  @@index([createdAt])
  @@map("audit_logs")
}

model SystemConfig {
  id                    String              @id @default(uuid()) @db.Uuid

  key                   String              @unique @db.VarChar(100)
  value                 Json
  description           String?             @db.Text

  isPublic              Boolean             @default(false) @map("is_public")

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  @@map("system_configs")
}

model LLMModel {
  id                    String              @id @default(uuid()) @db.Uuid

  provider              LLMProvider
  modelId               String              @map("model_id") @db.VarChar(50)
  displayName           String              @map("display_name") @db.VarChar(100)

  // Capabilities
  maxTokens             Int                 @map("max_tokens")
  supportsVision        Boolean             @default(false) @map("supports_vision")
  supportsFunctions     Boolean             @default(false) @map("supports_functions")
  supportsStreaming     Boolean             @default(true) @map("supports_streaming")

  // Pricing (per 1K tokens)
  inputPricePer1k       Decimal             @db.Decimal(10, 6) @map("input_price_per_1k")
  outputPricePer1k      Decimal             @db.Decimal(10, 6) @map("output_price_per_1k")

  // Limits
  minTier               SubscriptionTier    @default(FREE) @map("min_tier")

  isActive              Boolean             @default(true) @map("is_active")

  createdAt             DateTime            @default(now()) @map("created_at")
  updatedAt             DateTime            @updatedAt @map("updated_at")

  @@unique([provider, modelId])
  @@index([provider])
  @@index([isActive])
  @@map("llm_models")
}
```

---

## 4. Complete Data Models

### 4.1 Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                              ENTITY RELATIONSHIP DIAGRAM                                 │
└─────────────────────────────────────────────────────────────────────────────────────────┘

                                    ┌──────────────┐
                                    │     User     │
                                    └──────┬───────┘
                                           │
            ┌──────────────────────────────┼──────────────────────────────┐
            │              │               │               │              │
            ▼              ▼               ▼               ▼              ▼
    ┌───────────┐  ┌───────────┐  ┌──────────────┐  ┌─────────┐  ┌────────────┐
    │Subscription│  │  Wallet   │  │ Conversation │  │ Folder  │  │  Session   │
    └───────────┘  └───────────┘  └──────┬───────┘  └────┬────┘  └────────────┘
                                         │               │
                                         ▼               ▼
                                   ┌──────────┐   ┌─────────────┐
                                   │ Message  │   │ LibraryItem │
                                   └────┬─────┘   └──────┬──────┘
                                        │                │
                                        ▼                ▼
                                ┌──────────────┐  ┌─────────────┐
                                │ Attachment   │  │ LibraryFile │
                                └──────────────┘  └─────────────┘

    ┌─────────┐         ┌──────────┐         ┌─────────────┐
    │Solution │◄────────│SolutionJob│────────►│ Transaction │
    └────┬────┘         └────┬─────┘         └─────────────┘
         │                   │
         ▼                   ▼
    ┌─────────┐        ┌────────────┐
    │  Agent  │        │ JobStep    │
    └─────────┘        └────────────┘

    ┌─────────┐
    │  Team   │◄──────── TeamMember ────────► User
    └────┬────┘
         │
         ▼
    ┌───────────┐
    │TeamWallet │
    └───────────┘
```

### 4.2 Key Relationships

| Relationship | Type | Description |
|-------------|------|-------------|
| User → Subscription | 1:1 | Each user has one subscription |
| User → Wallet | 1:1 | Each user has one wallet |
| User → Conversations | 1:N | User can have many conversations |
| User → Sessions | 1:N | User can have multiple active sessions |
| Conversation → Messages | 1:N | Conversation contains many messages |
| Solution → SolutionJobs | 1:N | Solution can have many job executions |
| SolutionJob → SolutionJobSteps | 1:N | Job has multiple execution steps |
| Solution → Agents | N:M | Solutions use multiple agents |
| Team → Users | N:M | Teams have many members |
| LibraryItem → Tags | N:M | Items can have multiple tags |

---

## 5. Redis Caching Architecture

### 5.1 Redis Configuration

```conf
# redis.conf

# Memory Management
maxmemory 4gb
maxmemory-policy allkeys-lru

# Persistence (for queue durability)
appendonly yes
appendfsync everysec
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb

# RDB Snapshots
save 900 1
save 300 10
save 60 10000

# Connection Settings
tcp-keepalive 300
timeout 0

# Security
requirepass ${REDIS_PASSWORD}

# Performance
tcp-backlog 511
io-threads 4
io-threads-do-reads yes
```

### 5.2 Cache Key Structure

```typescript
// src/config/redis-keys.ts

export const RedisKeys = {
  // Session Management
  session: (sessionId: string) => `session:${sessionId}`,
  userSessions: (userId: string) => `user:${userId}:sessions`,

  // User Cache
  user: (userId: string) => `user:${userId}`,
  userPreferences: (userId: string) => `user:${userId}:preferences`,
  userSubscription: (userId: string) => `user:${userId}:subscription`,
  userWallet: (userId: string) => `user:${userId}:wallet`,

  // Rate Limiting
  rateLimit: (identifier: string, action: string) =>
    `ratelimit:${action}:${identifier}`,
  apiRateLimit: (apiKeyId: string) => `ratelimit:api:${apiKeyId}`,

  // Conversation Cache
  conversation: (conversationId: string) => `conversation:${conversationId}`,
  conversationMessages: (conversationId: string) =>
    `conversation:${conversationId}:messages`,
  userConversations: (userId: string) => `user:${userId}:conversations`,

  // Solution Cache
  solution: (solutionId: string) => `solution:${solutionId}`,
  solutionsList: () => `solutions:list`,
  solutionsByCategory: (category: string) => `solutions:category:${category}`,

  // Job Status
  jobStatus: (jobId: string) => `job:${jobId}:status`,
  jobProgress: (jobId: string) => `job:${jobId}:progress`,
  userActiveJobs: (userId: string) => `user:${userId}:active_jobs`,

  // Real-time
  userOnlineStatus: (userId: string) => `user:${userId}:online`,
  userSocketId: (userId: string) => `user:${userId}:socket`,
  roomMembers: (roomId: string) => `room:${roomId}:members`,

  // LLM Response Cache
  llmCache: (hash: string) => `llm:cache:${hash}`,

  // Feature Flags
  featureFlag: (flag: string) => `feature:${flag}`,

  // System
  systemConfig: (key: string) => `config:${key}`,
  maintenanceMode: () => `system:maintenance`,
};

// TTL Constants (in seconds)
export const RedisTTL = {
  SESSION: 7 * 24 * 60 * 60,        // 7 days
  USER_CACHE: 5 * 60,               // 5 minutes
  CONVERSATION_CACHE: 10 * 60,      // 10 minutes
  SOLUTION_CACHE: 60 * 60,          // 1 hour
  LLM_CACHE: 24 * 60 * 60,          // 24 hours
  RATE_LIMIT: 60,                   // 1 minute
  ONLINE_STATUS: 5 * 60,            // 5 minutes
  JOB_STATUS: 60 * 60,              // 1 hour
};
```

### 5.3 Redis Service Implementation

```typescript
// src/services/redis.service.ts

import Redis from 'ioredis';
import { RedisKeys, RedisTTL } from '../config/redis-keys';

export class RedisService {
  private client: Redis;
  private subscriber: Redis;
  private publisher: Redis;

  constructor() {
    const config = {
      host: process.env.REDIS_HOST || 'localhost',
      port: parseInt(process.env.REDIS_PORT || '6379'),
      password: process.env.REDIS_PASSWORD,
      db: parseInt(process.env.REDIS_DB || '0'),
      maxRetriesPerRequest: 3,
      retryStrategy: (times: number) => {
        if (times > 3) return null;
        return Math.min(times * 200, 2000);
      },
    };

    this.client = new Redis(config);
    this.subscriber = new Redis(config);
    this.publisher = new Redis(config);

    this.setupEventHandlers();
  }

  private setupEventHandlers(): void {
    this.client.on('error', (err) => {
      console.error('Redis Client Error:', err);
    });

    this.client.on('connect', () => {
      console.log('Redis Client Connected');
    });
  }

  // ==================== Basic Operations ====================

  async get<T>(key: string): Promise<T | null> {
    const value = await this.client.get(key);
    if (!value) return null;
    try {
      return JSON.parse(value) as T;
    } catch {
      return value as unknown as T;
    }
  }

  async set(key: string, value: any, ttl?: number): Promise<void> {
    const serialized = typeof value === 'string' ? value : JSON.stringify(value);
    if (ttl) {
      await this.client.setex(key, ttl, serialized);
    } else {
      await this.client.set(key, serialized);
    }
  }

  async del(key: string | string[]): Promise<void> {
    await this.client.del(...(Array.isArray(key) ? key : [key]));
  }

  async exists(key: string): Promise<boolean> {
    return (await this.client.exists(key)) === 1;
  }

  async expire(key: string, ttl: number): Promise<void> {
    await this.client.expire(key, ttl);
  }

  // ==================== Session Management ====================

  async setSession(sessionId: string, data: any): Promise<void> {
    await this.set(
      RedisKeys.session(sessionId),
      data,
      RedisTTL.SESSION
    );
  }

  async getSession(sessionId: string): Promise<any> {
    return this.get(RedisKeys.session(sessionId));
  }

  async deleteSession(sessionId: string): Promise<void> {
    await this.del(RedisKeys.session(sessionId));
  }

  // ==================== Rate Limiting ====================

  async checkRateLimit(
    identifier: string,
    action: string,
    limit: number,
    windowSeconds: number
  ): Promise<{ allowed: boolean; remaining: number; resetAt: number }> {
    const key = RedisKeys.rateLimit(identifier, action);
    const now = Date.now();
    const windowStart = now - windowSeconds * 1000;

    // Use sorted set for sliding window
    const multi = this.client.multi();
    multi.zremrangebyscore(key, 0, windowStart);
    multi.zadd(key, now, `${now}`);
    multi.zcard(key);
    multi.expire(key, windowSeconds);

    const results = await multi.exec();
    const count = results?.[2]?.[1] as number || 0;

    return {
      allowed: count <= limit,
      remaining: Math.max(0, limit - count),
      resetAt: now + windowSeconds * 1000,
    };
  }

  // ==================== Caching Helpers ====================

  async cacheUser(userId: string, userData: any): Promise<void> {
    await this.set(RedisKeys.user(userId), userData, RedisTTL.USER_CACHE);
  }

  async getCachedUser(userId: string): Promise<any> {
    return this.get(RedisKeys.user(userId));
  }

  async invalidateUserCache(userId: string): Promise<void> {
    const keys = [
      RedisKeys.user(userId),
      RedisKeys.userPreferences(userId),
      RedisKeys.userSubscription(userId),
      RedisKeys.userWallet(userId),
    ];
    await this.del(keys);
  }

  async cacheConversation(conversationId: string, data: any): Promise<void> {
    await this.set(
      RedisKeys.conversation(conversationId),
      data,
      RedisTTL.CONVERSATION_CACHE
    );
  }

  // ==================== Pub/Sub ====================

  async publish(channel: string, message: any): Promise<void> {
    const serialized = typeof message === 'string'
      ? message
      : JSON.stringify(message);
    await this.publisher.publish(channel, serialized);
  }

  subscribe(channel: string, callback: (message: any) => void): void {
    this.subscriber.subscribe(channel);
    this.subscriber.on('message', (ch, message) => {
      if (ch === channel) {
        try {
          callback(JSON.parse(message));
        } catch {
          callback(message);
        }
      }
    });
  }

  // ==================== Online Status ====================

  async setUserOnline(userId: string, socketId: string): Promise<void> {
    await Promise.all([
      this.set(RedisKeys.userOnlineStatus(userId), true, RedisTTL.ONLINE_STATUS),
      this.set(RedisKeys.userSocketId(userId), socketId, RedisTTL.ONLINE_STATUS),
    ]);
  }

  async setUserOffline(userId: string): Promise<void> {
    await this.del([
      RedisKeys.userOnlineStatus(userId),
      RedisKeys.userSocketId(userId),
    ]);
  }

  async isUserOnline(userId: string): Promise<boolean> {
    return this.exists(RedisKeys.userOnlineStatus(userId));
  }

  // ==================== LLM Response Cache ====================

  async cacheLLMResponse(
    provider: string,
    model: string,
    messages: any[],
    response: any
  ): Promise<void> {
    const hash = this.hashLLMRequest(provider, model, messages);
    await this.set(RedisKeys.llmCache(hash), response, RedisTTL.LLM_CACHE);
  }

  async getCachedLLMResponse(
    provider: string,
    model: string,
    messages: any[]
  ): Promise<any> {
    const hash = this.hashLLMRequest(provider, model, messages);
    return this.get(RedisKeys.llmCache(hash));
  }

  private hashLLMRequest(
    provider: string,
    model: string,
    messages: any[]
  ): string {
    const crypto = require('crypto');
    const content = JSON.stringify({ provider, model, messages });
    return crypto.createHash('sha256').update(content).digest('hex');
  }

  // ==================== Cleanup ====================

  async disconnect(): Promise<void> {
    await Promise.all([
      this.client.quit(),
      this.subscriber.quit(),
      this.publisher.quit(),
    ]);
  }
}

export const redisService = new RedisService();
```

### 5.4 BullMQ Queue Configuration

```typescript
// src/queues/queue.config.ts

import { Queue, Worker, QueueScheduler } from 'bullmq';
import Redis from 'ioredis';

const connection = new Redis({
  host: process.env.REDIS_HOST || 'localhost',
  port: parseInt(process.env.REDIS_PORT || '6379'),
  password: process.env.REDIS_PASSWORD,
  maxRetriesPerRequest: null,
});

// Queue Names
export const QUEUE_NAMES = {
  SOLUTION_PROCESSING: 'solution-processing',
  EMAIL_NOTIFICATIONS: 'email-notifications',
  FILE_PROCESSING: 'file-processing',
  ANALYTICS_AGGREGATION: 'analytics-aggregation',
  WEBHOOK_DELIVERY: 'webhook-delivery',
  CLEANUP: 'cleanup',
} as const;

// Queue Configurations
export const queueConfigs = {
  [QUEUE_NAMES.SOLUTION_PROCESSING]: {
    defaultJobOptions: {
      attempts: 3,
      backoff: {
        type: 'exponential',
        delay: 5000,
      },
      removeOnComplete: {
        age: 24 * 60 * 60, // 24 hours
        count: 1000,
      },
      removeOnFail: {
        age: 7 * 24 * 60 * 60, // 7 days
      },
    },
  },
  [QUEUE_NAMES.EMAIL_NOTIFICATIONS]: {
    defaultJobOptions: {
      attempts: 5,
      backoff: {
        type: 'exponential',
        delay: 10000,
      },
      removeOnComplete: true,
    },
  },
  [QUEUE_NAMES.FILE_PROCESSING]: {
    defaultJobOptions: {
      attempts: 3,
      backoff: {
        type: 'fixed',
        delay: 30000,
      },
      timeout: 5 * 60 * 1000, // 5 minutes
    },
  },
};

// Create Queues
export const queues = {
  solutionProcessing: new Queue(QUEUE_NAMES.SOLUTION_PROCESSING, {
    connection,
    ...queueConfigs[QUEUE_NAMES.SOLUTION_PROCESSING],
  }),
  emailNotifications: new Queue(QUEUE_NAMES.EMAIL_NOTIFICATIONS, {
    connection,
    ...queueConfigs[QUEUE_NAMES.EMAIL_NOTIFICATIONS],
  }),
  fileProcessing: new Queue(QUEUE_NAMES.FILE_PROCESSING, {
    connection,
    ...queueConfigs[QUEUE_NAMES.FILE_PROCESSING],
  }),
};

// Queue Schedulers (for delayed jobs)
export const schedulers = Object.values(QUEUE_NAMES).map(
  (name) => new QueueScheduler(name, { connection })
);
```

---

## 6. Elasticsearch Configuration

### 6.1 Elasticsearch Setup

```yaml
# elasticsearch.yml

cluster.name: multinotes-cluster
node.name: multinotes-node-1

# Paths
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch

# Network
network.host: 0.0.0.0
http.port: 9200

# Discovery (single node)
discovery.type: single-node

# Memory
bootstrap.memory_lock: true

# Security
xpack.security.enabled: true
xpack.security.transport.ssl.enabled: true

# Index Settings
action.auto_create_index: true
```

### 6.2 Index Mappings

```typescript
// src/search/elasticsearch-mappings.ts

export const conversationMapping = {
  settings: {
    number_of_shards: 2,
    number_of_replicas: 0,
    analysis: {
      analyzer: {
        content_analyzer: {
          type: 'custom',
          tokenizer: 'standard',
          filter: ['lowercase', 'stop', 'snowball'],
        },
      },
    },
  },
  mappings: {
    properties: {
      id: { type: 'keyword' },
      userId: { type: 'keyword' },
      teamId: { type: 'keyword' },
      title: {
        type: 'text',
        analyzer: 'content_analyzer',
        fields: {
          keyword: { type: 'keyword' },
        },
      },
      type: { type: 'keyword' },
      messageCount: { type: 'integer' },
      totalTokensUsed: { type: 'integer' },
      isArchived: { type: 'boolean' },
      isPinned: { type: 'boolean' },
      lastMessageAt: { type: 'date' },
      createdAt: { type: 'date' },
      updatedAt: { type: 'date' },
    },
  },
};

export const messageMapping = {
  settings: {
    number_of_shards: 4,
    number_of_replicas: 0,
    analysis: {
      analyzer: {
        content_analyzer: {
          type: 'custom',
          tokenizer: 'standard',
          filter: ['lowercase', 'stop', 'snowball'],
        },
      },
    },
  },
  mappings: {
    properties: {
      id: { type: 'keyword' },
      conversationId: { type: 'keyword' },
      userId: { type: 'keyword' },
      role: { type: 'keyword' },
      content: {
        type: 'text',
        analyzer: 'content_analyzer',
      },
      llmProvider: { type: 'keyword' },
      modelId: { type: 'keyword' },
      totalTokens: { type: 'integer' },
      rating: { type: 'integer' },
      createdAt: { type: 'date' },
    },
  },
};

export const libraryItemMapping = {
  settings: {
    number_of_shards: 2,
    number_of_replicas: 0,
    analysis: {
      analyzer: {
        content_analyzer: {
          type: 'custom',
          tokenizer: 'standard',
          filter: ['lowercase', 'stop', 'snowball'],
        },
      },
    },
  },
  mappings: {
    properties: {
      id: { type: 'keyword' },
      userId: { type: 'keyword' },
      folderId: { type: 'keyword' },
      title: {
        type: 'text',
        analyzer: 'content_analyzer',
        fields: {
          keyword: { type: 'keyword' },
          suggest: {
            type: 'completion',
          },
        },
      },
      content: {
        type: 'text',
        analyzer: 'content_analyzer',
      },
      contentType: { type: 'keyword' },
      sourceType: { type: 'keyword' },
      tags: { type: 'keyword' },
      isFavorite: { type: 'boolean' },
      wordCount: { type: 'integer' },
      createdAt: { type: 'date' },
      updatedAt: { type: 'date' },
    },
  },
};

export const solutionMapping = {
  settings: {
    number_of_shards: 1,
    number_of_replicas: 0,
  },
  mappings: {
    properties: {
      id: { type: 'keyword' },
      name: {
        type: 'text',
        fields: {
          keyword: { type: 'keyword' },
          suggest: { type: 'completion' },
        },
      },
      slug: { type: 'keyword' },
      description: { type: 'text' },
      shortDescription: { type: 'text' },
      category: { type: 'keyword' },
      subcategory: { type: 'keyword' },
      tags: { type: 'keyword' },
      minTier: { type: 'keyword' },
      totalUsageCount: { type: 'integer' },
      averageRating: { type: 'float' },
      isActive: { type: 'boolean' },
      isFeatured: { type: 'boolean' },
      createdAt: { type: 'date' },
    },
  },
};
```

### 6.3 Elasticsearch Service

```typescript
// src/services/elasticsearch.service.ts

import { Client } from '@elastic/elasticsearch';
import {
  conversationMapping,
  messageMapping,
  libraryItemMapping,
  solutionMapping,
} from '../search/elasticsearch-mappings';

export class ElasticsearchService {
  private client: Client;

  constructor() {
    this.client = new Client({
      node: process.env.ELASTICSEARCH_URL || 'http://localhost:9200',
      auth: {
        username: process.env.ELASTICSEARCH_USER || 'elastic',
        password: process.env.ELASTICSEARCH_PASSWORD || '',
      },
    });
  }

  // ==================== Index Management ====================

  async createIndices(): Promise<void> {
    const indices = [
      { name: 'conversations', mapping: conversationMapping },
      { name: 'messages', mapping: messageMapping },
      { name: 'library_items', mapping: libraryItemMapping },
      { name: 'solutions', mapping: solutionMapping },
    ];

    for (const { name, mapping } of indices) {
      const exists = await this.client.indices.exists({ index: name });
      if (!exists) {
        await this.client.indices.create({
          index: name,
          body: mapping,
        });
        console.log(`Created index: ${name}`);
      }
    }
  }

  // ==================== Indexing ====================

  async indexDocument(
    index: string,
    id: string,
    document: any
  ): Promise<void> {
    await this.client.index({
      index,
      id,
      body: document,
      refresh: true,
    });
  }

  async bulkIndex(
    index: string,
    documents: Array<{ id: string; document: any }>
  ): Promise<void> {
    const operations = documents.flatMap(({ id, document }) => [
      { index: { _index: index, _id: id } },
      document,
    ]);

    await this.client.bulk({
      body: operations,
      refresh: true,
    });
  }

  async deleteDocument(index: string, id: string): Promise<void> {
    await this.client.delete({
      index,
      id,
      refresh: true,
    });
  }

  // ==================== Search ====================

  async searchMessages(
    userId: string,
    query: string,
    options: {
      conversationId?: string;
      from?: number;
      size?: number;
    } = {}
  ): Promise<any> {
    const { conversationId, from = 0, size = 20 } = options;

    const must: any[] = [
      { term: { userId } },
      {
        multi_match: {
          query,
          fields: ['content'],
          type: 'best_fields',
          fuzziness: 'AUTO',
        },
      },
    ];

    if (conversationId) {
      must.push({ term: { conversationId } });
    }

    const result = await this.client.search({
      index: 'messages',
      body: {
        query: { bool: { must } },
        from,
        size,
        sort: [{ createdAt: 'desc' }],
        highlight: {
          fields: {
            content: {
              pre_tags: ['<mark>'],
              post_tags: ['</mark>'],
              fragment_size: 150,
            },
          },
        },
      },
    });

    return {
      total: result.hits.total,
      hits: result.hits.hits.map((hit: any) => ({
        ...hit._source,
        id: hit._id,
        highlight: hit.highlight,
        score: hit._score,
      })),
    };
  }

  async searchLibraryItems(
    userId: string,
    query: string,
    options: {
      folderId?: string;
      tags?: string[];
      from?: number;
      size?: number;
    } = {}
  ): Promise<any> {
    const { folderId, tags, from = 0, size = 20 } = options;

    const must: any[] = [
      { term: { userId } },
      {
        multi_match: {
          query,
          fields: ['title^2', 'content'],
          type: 'best_fields',
          fuzziness: 'AUTO',
        },
      },
    ];

    if (folderId) {
      must.push({ term: { folderId } });
    }

    if (tags && tags.length > 0) {
      must.push({ terms: { tags } });
    }

    const result = await this.client.search({
      index: 'library_items',
      body: {
        query: { bool: { must } },
        from,
        size,
        sort: [
          { _score: 'desc' },
          { updatedAt: 'desc' },
        ],
        highlight: {
          fields: {
            title: {},
            content: {
              fragment_size: 200,
              number_of_fragments: 3,
            },
          },
        },
      },
    });

    return {
      total: result.hits.total,
      hits: result.hits.hits.map((hit: any) => ({
        ...hit._source,
        id: hit._id,
        highlight: hit.highlight,
        score: hit._score,
      })),
    };
  }

  async searchSolutions(
    query: string,
    options: {
      category?: string;
      minTier?: string;
      from?: number;
      size?: number;
    } = {}
  ): Promise<any> {
    const { category, minTier, from = 0, size = 20 } = options;

    const must: any[] = [
      { term: { isActive: true } },
    ];

    const should: any[] = [];

    if (query) {
      should.push(
        {
          multi_match: {
            query,
            fields: ['name^3', 'description^2', 'shortDescription', 'tags'],
            type: 'best_fields',
            fuzziness: 'AUTO',
          },
        },
        {
          match_phrase_prefix: {
            name: {
              query,
              boost: 4,
            },
          },
        }
      );
    }

    if (category) {
      must.push({ term: { category } });
    }

    const result = await this.client.search({
      index: 'solutions',
      body: {
        query: {
          bool: {
            must,
            should,
            minimum_should_match: query ? 1 : 0,
          },
        },
        from,
        size,
        sort: [
          { isFeatured: 'desc' },
          { _score: 'desc' },
          { totalUsageCount: 'desc' },
        ],
      },
    });

    return {
      total: result.hits.total,
      hits: result.hits.hits.map((hit: any) => ({
        ...hit._source,
        id: hit._id,
        score: hit._score,
      })),
    };
  }

  // ==================== Autocomplete ====================

  async suggestSolutions(prefix: string): Promise<string[]> {
    const result = await this.client.search({
      index: 'solutions',
      body: {
        suggest: {
          solution_suggest: {
            prefix,
            completion: {
              field: 'name.suggest',
              size: 10,
              skip_duplicates: true,
            },
          },
        },
      },
    });

    return result.suggest.solution_suggest[0].options.map(
      (option: any) => option.text
    );
  }

  async suggestLibraryItems(
    userId: string,
    prefix: string
  ): Promise<string[]> {
    const result = await this.client.search({
      index: 'library_items',
      body: {
        query: {
          bool: {
            must: [{ term: { userId } }],
          },
        },
        suggest: {
          item_suggest: {
            prefix,
            completion: {
              field: 'title.suggest',
              size: 10,
              skip_duplicates: true,
            },
          },
        },
      },
    });

    return result.suggest.item_suggest[0].options.map(
      (option: any) => option.text
    );
  }
}

export const elasticsearchService = new ElasticsearchService();
```

---

## 7. Database Optimization

### 7.1 PostgreSQL Indexes

```sql
-- Additional indexes for performance

-- Users
CREATE INDEX CONCURRENTLY idx_users_email_lower ON users (LOWER(email));
CREATE INDEX CONCURRENTLY idx_users_created_at_desc ON users (created_at DESC);

-- Conversations
CREATE INDEX CONCURRENTLY idx_conversations_user_type ON conversations (user_id, type);
CREATE INDEX CONCURRENTLY idx_conversations_last_message ON conversations (user_id, last_message_at DESC NULLS LAST);
CREATE INDEX CONCURRENTLY idx_conversations_active ON conversations (user_id) WHERE deleted_at IS NULL AND is_archived = false;

-- Messages
CREATE INDEX CONCURRENTLY idx_messages_conversation_created ON messages (conversation_id, created_at DESC);
CREATE INDEX CONCURRENTLY idx_messages_user_created ON messages (user_id, created_at DESC);

-- Solution Jobs
CREATE INDEX CONCURRENTLY idx_solution_jobs_user_status ON solution_jobs (user_id, status);
CREATE INDEX CONCURRENTLY idx_solution_jobs_pending ON solution_jobs (status, priority DESC, created_at ASC) WHERE status = 'PENDING';
CREATE INDEX CONCURRENTLY idx_solution_jobs_processing ON solution_jobs (status) WHERE status = 'PROCESSING';

-- Transactions
CREATE INDEX CONCURRENTLY idx_transactions_user_created ON transactions (user_id, created_at DESC);
CREATE INDEX CONCURRENTLY idx_transactions_user_type ON transactions (user_id, type, created_at DESC);

-- Library Items
CREATE INDEX CONCURRENTLY idx_library_items_user_folder ON library_items (user_id, folder_id);
CREATE INDEX CONCURRENTLY idx_library_items_favorites ON library_items (user_id) WHERE is_favorite = true;

-- Usage Records - Partitioned by month for better performance
CREATE INDEX CONCURRENTLY idx_usage_records_user_date ON usage_records (user_id, created_at DESC);

-- Full-text search indexes
CREATE INDEX CONCURRENTLY idx_messages_content_gin ON messages USING gin (to_tsvector('english', content));
CREATE INDEX CONCURRENTLY idx_library_items_content_gin ON library_items USING gin (to_tsvector('english', title || ' ' || content));
```

### 7.2 Query Optimization Views

```sql
-- Materialized view for user statistics
CREATE MATERIALIZED VIEW user_statistics AS
SELECT
    u.id AS user_id,
    COUNT(DISTINCT c.id) AS total_conversations,
    COUNT(DISTINCT m.id) AS total_messages,
    COUNT(DISTINCT sj.id) AS total_solution_jobs,
    COALESCE(SUM(m.total_tokens), 0) AS total_tokens_used,
    COALESCE(SUM(t.amount) FILTER (WHERE t.type = 'DEBIT'), 0) AS total_spent,
    MAX(c.created_at) AS last_conversation_at,
    MAX(sj.created_at) AS last_solution_job_at
FROM users u
LEFT JOIN conversations c ON u.id = c.user_id AND c.deleted_at IS NULL
LEFT JOIN messages m ON c.id = m.conversation_id AND m.deleted_at IS NULL
LEFT JOIN solution_jobs sj ON u.id = sj.user_id
LEFT JOIN transactions t ON u.id = t.user_id AND t.status = 'COMPLETED'
GROUP BY u.id;

CREATE UNIQUE INDEX idx_user_statistics_user_id ON user_statistics (user_id);

-- Refresh function (run periodically)
CREATE OR REPLACE FUNCTION refresh_user_statistics()
RETURNS void AS $$
BEGIN
    REFRESH MATERIALIZED VIEW CONCURRENTLY user_statistics;
END;
$$ LANGUAGE plpgsql;

-- Materialized view for solution statistics
CREATE MATERIALIZED VIEW solution_statistics AS
SELECT
    s.id AS solution_id,
    s.name,
    s.category,
    COUNT(sj.id) AS total_jobs,
    COUNT(sj.id) FILTER (WHERE sj.status = 'COMPLETED') AS completed_jobs,
    COUNT(sj.id) FILTER (WHERE sj.status = 'FAILED') AS failed_jobs,
    AVG(sj.execution_time_ms) FILTER (WHERE sj.status = 'COMPLETED') AS avg_execution_time_ms,
    AVG(sj.total_tokens_used) FILTER (WHERE sj.status = 'COMPLETED') AS avg_tokens_used,
    SUM(sj.total_cost) AS total_revenue
FROM solutions s
LEFT JOIN solution_jobs sj ON s.id = sj.solution_id
GROUP BY s.id, s.name, s.category;

CREATE UNIQUE INDEX idx_solution_statistics_id ON solution_statistics (solution_id);
```

### 7.3 Database Partitioning

```sql
-- Partition usage_records by month
CREATE TABLE usage_records_partitioned (
    id UUID DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL,
    resource_type VARCHAR(50) NOT NULL,
    resource_id UUID,
    llm_provider VARCHAR(20),
    model_id VARCHAR(50),
    prompt_tokens INT DEFAULT 0,
    completion_tokens INT DEFAULT 0,
    total_tokens INT DEFAULT 0,
    cost DECIMAL(10, 6) DEFAULT 0,
    request_duration_ms INT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);

-- Create partitions for each month
CREATE TABLE usage_records_2026_01 PARTITION OF usage_records_partitioned
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');

CREATE TABLE usage_records_2026_02 PARTITION OF usage_records_partitioned
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');

-- Continue for future months...

-- Function to auto-create partitions
CREATE OR REPLACE FUNCTION create_usage_partition()
RETURNS void AS $$
DECLARE
    partition_date DATE;
    partition_name TEXT;
    start_date DATE;
    end_date DATE;
BEGIN
    partition_date := DATE_TRUNC('month', NOW() + INTERVAL '1 month');
    partition_name := 'usage_records_' || TO_CHAR(partition_date, 'YYYY_MM');
    start_date := partition_date;
    end_date := partition_date + INTERVAL '1 month';

    IF NOT EXISTS (
        SELECT 1 FROM pg_class WHERE relname = partition_name
    ) THEN
        EXECUTE FORMAT(
            'CREATE TABLE %I PARTITION OF usage_records_partitioned FOR VALUES FROM (%L) TO (%L)',
            partition_name, start_date, end_date
        );
    END IF;
END;
$$ LANGUAGE plpgsql;

-- Schedule partition creation (run monthly via cron)
```

---

## 8. Migration Strategy

### 8.1 Prisma Migration Commands

```bash
# Generate migration from schema changes
npx prisma migrate dev --name init

# Apply migrations in production
npx prisma migrate deploy

# Reset database (development only)
npx prisma migrate reset

# Generate Prisma Client
npx prisma generate

# View migration status
npx prisma migrate status
```

### 8.2 Seed Data Script

```typescript
// prisma/seed.ts

import { PrismaClient, LLMProvider, SubscriptionTier } from '@prisma/client';

const prisma = new PrismaClient();

async function main() {
  console.log('Starting database seed...');

  // ==================== LLM Models ====================
  const llmModels = [
    {
      provider: LLMProvider.OPENAI,
      modelId: 'gpt-4-turbo',
      displayName: 'GPT-4 Turbo',
      maxTokens: 128000,
      supportsVision: true,
      supportsFunctions: true,
      supportsStreaming: true,
      inputPricePer1k: 0.01,
      outputPricePer1k: 0.03,
      minTier: SubscriptionTier.FREE,
    },
    {
      provider: LLMProvider.OPENAI,
      modelId: 'gpt-4o',
      displayName: 'GPT-4o',
      maxTokens: 128000,
      supportsVision: true,
      supportsFunctions: true,
      supportsStreaming: true,
      inputPricePer1k: 0.005,
      outputPricePer1k: 0.015,
      minTier: SubscriptionTier.FREE,
    },
    {
      provider: LLMProvider.ANTHROPIC,
      modelId: 'claude-3-5-sonnet-20241022',
      displayName: 'Claude 3.5 Sonnet',
      maxTokens: 200000,
      supportsVision: true,
      supportsFunctions: true,
      supportsStreaming: true,
      inputPricePer1k: 0.003,
      outputPricePer1k: 0.015,
      minTier: SubscriptionTier.FREE,
    },
    {
      provider: LLMProvider.ANTHROPIC,
      modelId: 'claude-3-opus-20240229',
      displayName: 'Claude 3 Opus',
      maxTokens: 200000,
      supportsVision: true,
      supportsFunctions: true,
      supportsStreaming: true,
      inputPricePer1k: 0.015,
      outputPricePer1k: 0.075,
      minTier: SubscriptionTier.PROFESSIONAL,
    },
    {
      provider: LLMProvider.GOOGLE,
      modelId: 'gemini-1.5-pro',
      displayName: 'Gemini 1.5 Pro',
      maxTokens: 1000000,
      supportsVision: true,
      supportsFunctions: true,
      supportsStreaming: true,
      inputPricePer1k: 0.00125,
      outputPricePer1k: 0.005,
      minTier: SubscriptionTier.FREE,
    },
  ];

  for (const model of llmModels) {
    await prisma.lLMModel.upsert({
      where: {
        provider_modelId: {
          provider: model.provider,
          modelId: model.modelId,
        },
      },
      update: model,
      create: model,
    });
  }
  console.log('LLM models seeded');

  // ==================== AI Agents ====================
  const agents = [
    {
      name: 'Content Writer',
      slug: 'content-writer',
      description: 'Expert at creating engaging, well-structured content for various purposes.',
      llmProvider: LLMProvider.OPENAI,
      modelId: 'gpt-4-turbo',
      systemPrompt: `You are an expert content writer. You create engaging, well-structured content that is clear, concise, and tailored to the target audience. You follow best practices for SEO and readability.`,
      temperature: 0.7,
      maxTokens: 4096,
      capabilities: ['writing', 'editing', 'seo'],
      isActive: true,
      isPublic: true,
    },
    {
      name: 'Code Analyst',
      slug: 'code-analyst',
      description: 'Specializes in code review, analysis, and optimization suggestions.',
      llmProvider: LLMProvider.ANTHROPIC,
      modelId: 'claude-3-5-sonnet-20241022',
      systemPrompt: `You are an expert code analyst. You review code for bugs, security issues, performance problems, and suggest improvements. You explain complex code clearly.`,
      temperature: 0.3,
      maxTokens: 8192,
      capabilities: ['code-review', 'debugging', 'optimization'],
      isActive: true,
      isPublic: true,
    },
    {
      name: 'Research Assistant',
      slug: 'research-assistant',
      description: 'Helps with research tasks, summarization, and information synthesis.',
      llmProvider: LLMProvider.OPENAI,
      modelId: 'gpt-4o',
      systemPrompt: `You are a research assistant. You help users find, analyze, and synthesize information. You provide well-sourced, balanced perspectives on topics.`,
      temperature: 0.5,
      maxTokens: 4096,
      capabilities: ['research', 'summarization', 'analysis'],
      isActive: true,
      isPublic: true,
    },
  ];

  for (const agent of agents) {
    await prisma.agent.upsert({
      where: { slug: agent.slug },
      update: agent,
      create: agent,
    });
  }
  console.log('Agents seeded');

  // ==================== Solutions ====================
  const solutions = [
    {
      name: 'Blog Post Generator',
      slug: 'blog-post-generator',
      description: 'Generate comprehensive, SEO-optimized blog posts on any topic with customizable tone and style.',
      shortDescription: 'Create engaging blog posts with AI assistance',
      category: 'content',
      subcategory: 'writing',
      tags: ['blog', 'seo', 'content-marketing'],
      color: '#6366f1',
      inputSchema: {
        type: 'object',
        properties: {
          topic: { type: 'string', description: 'Blog post topic' },
          keywords: { type: 'array', items: { type: 'string' } },
          tone: { type: 'string', enum: ['professional', 'casual', 'friendly', 'authoritative'] },
          wordCount: { type: 'number', minimum: 500, maximum: 5000 },
        },
        required: ['topic'],
      },
      pricingModel: 'per_use',
      basePrice: 0.50,
      pricePerUnit: 0.0001,
      unitType: 'token',
      minTier: SubscriptionTier.FREE,
      isActive: true,
      isFeatured: true,
    },
    {
      name: 'Code Reviewer',
      slug: 'code-reviewer',
      description: 'Get detailed code reviews with suggestions for improvements, bug detection, and best practices.',
      shortDescription: 'AI-powered code review and analysis',
      category: 'development',
      subcategory: 'code-quality',
      tags: ['code-review', 'bugs', 'best-practices'],
      color: '#10b981',
      inputSchema: {
        type: 'object',
        properties: {
          code: { type: 'string', description: 'Code to review' },
          language: { type: 'string', description: 'Programming language' },
          focusAreas: {
            type: 'array',
            items: {
              type: 'string',
              enum: ['security', 'performance', 'readability', 'bugs', 'best-practices']
            }
          },
        },
        required: ['code', 'language'],
      },
      pricingModel: 'per_use',
      basePrice: 0.25,
      pricePerUnit: 0.0001,
      unitType: 'token',
      minTier: SubscriptionTier.FREE,
      isActive: true,
      isFeatured: true,
    },
    {
      name: 'Document Summarizer',
      slug: 'document-summarizer',
      description: 'Summarize long documents, articles, or reports into concise, actionable summaries.',
      shortDescription: 'Summarize documents quickly and accurately',
      category: 'productivity',
      subcategory: 'summarization',
      tags: ['summary', 'documents', 'productivity'],
      color: '#f59e0b',
      inputSchema: {
        type: 'object',
        properties: {
          document: { type: 'string', description: 'Document content to summarize' },
          summaryLength: { type: 'string', enum: ['brief', 'detailed', 'comprehensive'] },
          format: { type: 'string', enum: ['paragraph', 'bullets', 'numbered'] },
        },
        required: ['document'],
      },
      pricingModel: 'per_use',
      basePrice: 0.15,
      pricePerUnit: 0.00008,
      unitType: 'token',
      minTier: SubscriptionTier.FREE,
      isActive: true,
      isFeatured: false,
    },
  ];

  for (const solution of solutions) {
    await prisma.solution.upsert({
      where: { slug: solution.slug },
      update: solution,
      create: solution,
    });
  }
  console.log('Solutions seeded');

  // ==================== System Config ====================
  const configs = [
    {
      key: 'maintenance_mode',
      value: { enabled: false, message: '' },
      description: 'System maintenance mode configuration',
      isPublic: true,
    },
    {
      key: 'feature_flags',
      value: {
        multi_llm_chat: true,
        group_chat: true,
        file_uploads: true,
        api_access: true,
        team_features: false,
      },
      description: 'Feature flags for enabling/disabling features',
      isPublic: true,
    },
    {
      key: 'rate_limits',
      value: {
        free: { requests_per_minute: 10, tokens_per_day: 10000 },
        starter: { requests_per_minute: 30, tokens_per_day: 100000 },
        professional: { requests_per_minute: 60, tokens_per_day: 500000 },
        business: { requests_per_minute: 120, tokens_per_day: 2000000 },
        enterprise: { requests_per_minute: 300, tokens_per_day: 10000000 },
      },
      description: 'Rate limits by subscription tier',
      isPublic: false,
    },
    {
      key: 'subscription_limits',
      value: {
        free: { monthly_tokens: 10000, max_conversations: 10, max_library_items: 50 },
        starter: { monthly_tokens: 100000, max_conversations: 100, max_library_items: 500 },
        professional: { monthly_tokens: 500000, max_conversations: -1, max_library_items: -1 },
        business: { monthly_tokens: 2000000, max_conversations: -1, max_library_items: -1 },
        enterprise: { monthly_tokens: -1, max_conversations: -1, max_library_items: -1 },
      },
      description: 'Resource limits by subscription tier (-1 = unlimited)',
      isPublic: false,
    },
  ];

  for (const config of configs) {
    await prisma.systemConfig.upsert({
      where: { key: config.key },
      update: config,
      create: config,
    });
  }
  console.log('System configs seeded');

  // ==================== Tags ====================
  const tags = [
    { name: 'important', color: '#ef4444' },
    { name: 'work', color: '#3b82f6' },
    { name: 'personal', color: '#10b981' },
    { name: 'research', color: '#8b5cf6' },
    { name: 'code', color: '#f59e0b' },
    { name: 'ideas', color: '#ec4899' },
  ];

  for (const tag of tags) {
    await prisma.tag.upsert({
      where: { name: tag.name },
      update: tag,
      create: tag,
    });
  }
  console.log('Tags seeded');

  console.log('Database seed completed successfully!');
}

main()
  .catch((e) => {
    console.error('Seed error:', e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

---

## 9. Backup & Recovery

### 9.1 Backup Strategy

```bash
#!/bin/bash
# /scripts/backup.sh

# Configuration
BACKUP_DIR="/var/backups/multinotes"
RETENTION_DAYS=30
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

# PostgreSQL Backup
echo "Starting PostgreSQL backup..."
PGPASSWORD=$POSTGRES_PASSWORD pg_dump \
  -h localhost \
  -U multinotes_user \
  -d multinotes_ai \
  -F c \
  -f "$BACKUP_DIR/postgres/multinotes_$TIMESTAMP.dump"

# Compress backup
gzip "$BACKUP_DIR/postgres/multinotes_$TIMESTAMP.dump"
echo "PostgreSQL backup completed"

# Redis Backup (RDB snapshot)
echo "Starting Redis backup..."
redis-cli -a $REDIS_PASSWORD BGSAVE
sleep 5
cp /var/lib/redis/dump.rdb "$BACKUP_DIR/redis/dump_$TIMESTAMP.rdb"
echo "Redis backup completed"

# Elasticsearch Snapshot
echo "Starting Elasticsearch snapshot..."
curl -X PUT "localhost:9200/_snapshot/multinotes_backup/snapshot_$TIMESTAMP?wait_for_completion=true" \
  -H "Content-Type: application/json" \
  -u elastic:$ELASTICSEARCH_PASSWORD
echo "Elasticsearch snapshot completed"

# MinIO Backup (using mc mirror)
echo "Starting MinIO backup..."
mc mirror minio/multinotes-files "$BACKUP_DIR/minio/$TIMESTAMP/" --overwrite
echo "MinIO backup completed"

# Cleanup old backups
echo "Cleaning up old backups..."
find $BACKUP_DIR -type f -mtime +$RETENTION_DAYS -delete
find $BACKUP_DIR -type d -empty -delete

echo "Backup completed successfully at $(date)"
```

### 9.2 Restore Procedures

```bash
#!/bin/bash
# /scripts/restore.sh

BACKUP_DATE=$1
BACKUP_DIR="/var/backups/multinotes"

if [ -z "$BACKUP_DATE" ]; then
  echo "Usage: ./restore.sh YYYYMMDD_HHMMSS"
  exit 1
fi

# Restore PostgreSQL
echo "Restoring PostgreSQL..."
gunzip -k "$BACKUP_DIR/postgres/multinotes_$BACKUP_DATE.dump.gz"
PGPASSWORD=$POSTGRES_PASSWORD pg_restore \
  -h localhost \
  -U multinotes_user \
  -d multinotes_ai \
  -c \
  "$BACKUP_DIR/postgres/multinotes_$BACKUP_DATE.dump"
rm "$BACKUP_DIR/postgres/multinotes_$BACKUP_DATE.dump"
echo "PostgreSQL restored"

# Restore Redis
echo "Restoring Redis..."
redis-cli -a $REDIS_PASSWORD SHUTDOWN NOSAVE
cp "$BACKUP_DIR/redis/dump_$BACKUP_DATE.rdb" /var/lib/redis/dump.rdb
chown redis:redis /var/lib/redis/dump.rdb
systemctl start redis
echo "Redis restored"

# Restore Elasticsearch
echo "Restoring Elasticsearch..."
curl -X POST "localhost:9200/_snapshot/multinotes_backup/snapshot_$BACKUP_DATE/_restore?wait_for_completion=true" \
  -H "Content-Type: application/json" \
  -u elastic:$ELASTICSEARCH_PASSWORD \
  -d '{
    "indices": "*",
    "include_global_state": false
  }'
echo "Elasticsearch restored"

# Restore MinIO
echo "Restoring MinIO..."
mc mirror "$BACKUP_DIR/minio/$BACKUP_DATE/" minio/multinotes-files --overwrite
echo "MinIO restored"

echo "Restore completed successfully at $(date)"
```

### 9.3 Cron Schedule

```cron
# /etc/cron.d/multinotes-backup

# Daily full backup at 2 AM
0 2 * * * root /scripts/backup.sh >> /var/log/multinotes-backup.log 2>&1

# Hourly WAL archive (PostgreSQL)
0 * * * * postgres /scripts/archive-wal.sh >> /var/log/wal-archive.log 2>&1

# Weekly cleanup of old backups
0 3 * * 0 root find /var/backups/multinotes -type f -mtime +30 -delete

# Daily refresh of materialized views
0 4 * * * postgres psql -d multinotes_ai -c "SELECT refresh_user_statistics();"

# Monthly partition creation
0 0 25 * * postgres psql -d multinotes_ai -c "SELECT create_usage_partition();"
```

---

## Summary

This Database Architecture document covers:

1. **PostgreSQL 16** as the primary database with comprehensive schema
2. **Prisma ORM** with complete model definitions for all entities
3. **Redis 7.x** for caching, sessions, rate limiting, and job queues
4. **Elasticsearch 8.x** for full-text search and analytics
5. **Performance optimizations** including indexes, partitioning, and materialized views
6. **Backup and recovery** procedures with automated scheduling

**Next Part:** Multi-Agent System Architecture (Part 5)

---

*Document Version: 1.0 | Last Updated: January 2026*
