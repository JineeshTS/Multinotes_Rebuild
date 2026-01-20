# Multinotes AI - Technical Architecture Document
## Part 6: Real-time & WebSocket Architecture

**Version:** 1.0
**Last Updated:** January 2026
**Document Type:** Technical Specification

---

## Table of Contents
1. [Real-time System Overview](#1-real-time-system-overview)
2. [Socket.io Server Architecture](#2-socketio-server-architecture)
3. [Event System Design](#3-event-system-design)
4. [Room & Channel Management](#4-room--channel-management)
5. [Message Streaming](#5-message-streaming)
6. [Presence & Status Management](#6-presence--status-management)
7. [Notification System](#7-notification-system)
8. [Scaling & High Availability](#8-scaling--high-availability)
9. [Client Integration](#9-client-integration)

---

## 1. Real-time System Overview

### 1.1 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                          REAL-TIME SYSTEM ARCHITECTURE                                   │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│  │                              CLIENT LAYER                                        │   │
│  │                                                                                   │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │   │
│  │  │   Web App   │  │  Mobile App │  │   Desktop   │  │   API       │            │   │
│  │  │  (Next.js)  │  │  (React    │  │   (Electron)│  │   Clients   │            │   │
│  │  │             │  │   Native)   │  │             │  │             │            │   │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘            │   │
│  │         │                 │                 │                 │                  │   │
│  └─────────┼─────────────────┼─────────────────┼─────────────────┼──────────────────┘   │
│            │                 │                 │                 │                      │
│            └─────────────────┼─────────────────┼─────────────────┘                      │
│                              │                 │                                         │
│                              ▼                 ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│  │                            NGINX (LOAD BALANCER)                                 │   │
│  │                    WebSocket Upgrade / Sticky Sessions                           │   │
│  └────────────────────────────────────┬────────────────────────────────────────────┘   │
│                                       │                                                 │
│                                       ▼                                                 │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│  │                           SOCKET.IO SERVER CLUSTER                               │   │
│  │                                                                                   │   │
│  │  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐            │   │
│  │  │   Socket Server   │  │   Socket Server   │  │   Socket Server   │            │   │
│  │  │      Node 1       │  │      Node 2       │  │      Node 3       │            │   │
│  │  │                   │  │                   │  │                   │            │   │
│  │  │  - Chat Handler   │  │  - Chat Handler   │  │  - Chat Handler   │            │   │
│  │  │  - Job Handler    │  │  - Job Handler    │  │  - Job Handler    │            │   │
│  │  │  - Presence       │  │  - Presence       │  │  - Presence       │            │   │
│  │  │  - Notifications  │  │  - Notifications  │  │  - Notifications  │            │   │
│  │  └─────────┬─────────┘  └─────────┬─────────┘  └─────────┬─────────┘            │   │
│  │            │                      │                      │                       │   │
│  └────────────┼──────────────────────┼──────────────────────┼───────────────────────┘   │
│               │                      │                      │                           │
│               └──────────────────────┼──────────────────────┘                           │
│                                      │                                                  │
│                                      ▼                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│  │                          REDIS ADAPTER (Pub/Sub)                                 │   │
│  │                                                                                   │   │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐                  │   │
│  │  │   Room Sync     │  │  Event Pub/Sub  │  │ Session Store   │                  │   │
│  │  └─────────────────┘  └─────────────────┘  └─────────────────┘                  │   │
│  └─────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                          │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Core Features

| Feature | Description | Priority |
|---------|-------------|----------|
| Chat Streaming | Real-time AI response streaming | Critical |
| Job Progress | Live solution job progress updates | Critical |
| Presence | User online/offline status | High |
| Notifications | Push notifications | High |
| Typing Indicators | Show when users/AI typing | Medium |
| Multi-device Sync | Sync across user devices | Medium |
| Group Chat | Real-time group messaging | High |

### 1.3 Connection Flow

```
┌────────┐     ┌─────────┐     ┌──────────┐     ┌───────────┐
│ Client │────▶│  Nginx  │────▶│ Socket.io│────▶│   Redis   │
└────────┘     └─────────┘     │  Server  │     │  Adapter  │
                               └──────────┘     └───────────┘
     │              │               │                │
     │   1. HTTP    │               │                │
     │   Upgrade    │               │                │
     │──────────────▶               │                │
     │              │               │                │
     │   2. WS      │  3. Forward   │                │
     │   Handshake  │──────────────▶│                │
     │              │               │                │
     │              │   4. Auth     │                │
     │              │   Verify      │                │
     │              │◀──────────────│                │
     │              │               │                │
     │   5. Connection              │  6. Register   │
     │   Established │              │   Socket       │
     │◀──────────────│              │───────────────▶│
     │              │               │                │
```

---

## 2. Socket.io Server Architecture

### 2.1 Server Setup

```typescript
// src/realtime/socket-server.ts

import { Server as HttpServer } from 'http';
import { Server, Socket } from 'socket.io';
import { createAdapter } from '@socket.io/redis-adapter';
import { createClient } from 'redis';
import { verifyToken } from '../utils/jwt';
import { ChatHandler } from './handlers/chat.handler';
import { JobHandler } from './handlers/job.handler';
import { PresenceHandler } from './handlers/presence.handler';
import { NotificationHandler } from './handlers/notification.handler';
import { RoomManager } from './room-manager';
import { logger } from '../utils/logger';

export interface SocketUser {
  id: string;
  email: string;
  role: string;
  deviceId?: string;
}

export interface AuthenticatedSocket extends Socket {
  user: SocketUser;
  joinedRooms: Set<string>;
}

export class SocketServer {
  private io: Server;
  private roomManager: RoomManager;
  private chatHandler: ChatHandler;
  private jobHandler: JobHandler;
  private presenceHandler: PresenceHandler;
  private notificationHandler: NotificationHandler;

  constructor(httpServer: HttpServer) {
    this.io = new Server(httpServer, {
      cors: {
        origin: process.env.CORS_ORIGINS?.split(',') || ['http://localhost:3000'],
        credentials: true,
      },
      pingInterval: 25000,
      pingTimeout: 60000,
      maxHttpBufferSize: 1e6, // 1MB
      transports: ['websocket', 'polling'],
    });

    this.roomManager = new RoomManager(this.io);
    this.chatHandler = new ChatHandler(this.io, this.roomManager);
    this.jobHandler = new JobHandler(this.io, this.roomManager);
    this.presenceHandler = new PresenceHandler(this.io);
    this.notificationHandler = new NotificationHandler(this.io);

    this.setupRedisAdapter();
    this.setupMiddleware();
    this.setupEventHandlers();
  }

  private async setupRedisAdapter(): Promise<void> {
    const pubClient = createClient({
      url: process.env.REDIS_URL || 'redis://localhost:6379',
    });

    const subClient = pubClient.duplicate();

    await Promise.all([pubClient.connect(), subClient.connect()]);

    this.io.adapter(createAdapter(pubClient, subClient));

    logger.info('Socket.io Redis adapter connected');
  }

  private setupMiddleware(): void {
    // Authentication middleware
    this.io.use(async (socket: Socket, next) => {
      try {
        const token = socket.handshake.auth.token ||
          socket.handshake.headers.authorization?.split(' ')[1];

        if (!token) {
          return next(new Error('Authentication required'));
        }

        const decoded = await verifyToken(token);

        (socket as AuthenticatedSocket).user = {
          id: decoded.userId,
          email: decoded.email,
          role: decoded.role,
        };

        (socket as AuthenticatedSocket).joinedRooms = new Set();

        next();
      } catch (error) {
        logger.error('Socket authentication failed:', error);
        next(new Error('Invalid token'));
      }
    });

    // Rate limiting middleware
    this.io.use((socket: Socket, next) => {
      const authSocket = socket as AuthenticatedSocket;

      // Simple in-memory rate limiting (use Redis for production)
      const key = `socket_rate:${authSocket.user.id}`;
      // Implementation would check Redis for rate limits

      next();
    });
  }

  private setupEventHandlers(): void {
    this.io.on('connection', async (socket: Socket) => {
      const authSocket = socket as AuthenticatedSocket;
      const userId = authSocket.user.id;

      logger.info(`Client connected: ${socket.id}, User: ${userId}`);

      // Join user's personal room for notifications
      await socket.join(`user:${userId}`);

      // Update presence
      await this.presenceHandler.handleConnect(authSocket);

      // Register event handlers
      this.registerChatHandlers(authSocket);
      this.registerJobHandlers(authSocket);
      this.registerPresenceHandlers(authSocket);
      this.registerNotificationHandlers(authSocket);

      // Handle disconnect
      socket.on('disconnect', async (reason) => {
        logger.info(`Client disconnected: ${socket.id}, Reason: ${reason}`);
        await this.presenceHandler.handleDisconnect(authSocket);
      });

      // Handle errors
      socket.on('error', (error) => {
        logger.error(`Socket error for ${socket.id}:`, error);
      });
    });
  }

  private registerChatHandlers(socket: AuthenticatedSocket): void {
    // Join conversation
    socket.on('chat:join', async (data) => {
      await this.chatHandler.handleJoinConversation(socket, data);
    });

    // Leave conversation
    socket.on('chat:leave', async (data) => {
      await this.chatHandler.handleLeaveConversation(socket, data);
    });

    // Send message
    socket.on('chat:message', async (data) => {
      await this.chatHandler.handleMessage(socket, data);
    });

    // Typing indicator
    socket.on('chat:typing', async (data) => {
      await this.chatHandler.handleTyping(socket, data);
    });

    // Stop typing
    socket.on('chat:stop_typing', async (data) => {
      await this.chatHandler.handleStopTyping(socket, data);
    });

    // Message feedback
    socket.on('chat:feedback', async (data) => {
      await this.chatHandler.handleFeedback(socket, data);
    });
  }

  private registerJobHandlers(socket: AuthenticatedSocket): void {
    // Subscribe to job updates
    socket.on('job:subscribe', async (data) => {
      await this.jobHandler.handleSubscribe(socket, data);
    });

    // Unsubscribe from job updates
    socket.on('job:unsubscribe', async (data) => {
      await this.jobHandler.handleUnsubscribe(socket, data);
    });

    // Cancel job
    socket.on('job:cancel', async (data) => {
      await this.jobHandler.handleCancel(socket, data);
    });
  }

  private registerPresenceHandlers(socket: AuthenticatedSocket): void {
    // Update status
    socket.on('presence:status', async (data) => {
      await this.presenceHandler.handleStatusUpdate(socket, data);
    });

    // Get online users
    socket.on('presence:get_online', async (data) => {
      await this.presenceHandler.handleGetOnline(socket, data);
    });
  }

  private registerNotificationHandlers(socket: AuthenticatedSocket): void {
    // Mark notification as read
    socket.on('notification:read', async (data) => {
      await this.notificationHandler.handleMarkRead(socket, data);
    });

    // Clear all notifications
    socket.on('notification:clear', async () => {
      await this.notificationHandler.handleClearAll(socket);
    });
  }

  // Public methods for emitting events from other parts of the application

  public emitToUser(userId: string, event: string, data: any): void {
    this.io.to(`user:${userId}`).emit(event, data);
  }

  public emitToConversation(
    conversationId: string,
    event: string,
    data: any
  ): void {
    this.io.to(`conversation:${conversationId}`).emit(event, data);
  }

  public emitToJob(jobId: string, event: string, data: any): void {
    this.io.to(`job:${jobId}`).emit(event, data);
  }

  public broadcast(event: string, data: any): void {
    this.io.emit(event, data);
  }

  public getIO(): Server {
    return this.io;
  }
}
```

### 2.2 Room Manager

```typescript
// src/realtime/room-manager.ts

import { Server, Socket } from 'socket.io';
import { AuthenticatedSocket } from './socket-server';
import { redisService } from '../services/redis.service';

export interface RoomInfo {
  id: string;
  type: 'conversation' | 'job' | 'team' | 'user';
  members: string[];
  createdAt: Date;
  metadata?: Record<string, any>;
}

export class RoomManager {
  private io: Server;
  private readonly ROOM_TTL = 24 * 60 * 60; // 24 hours

  constructor(io: Server) {
    this.io = io;
  }

  async joinRoom(
    socket: AuthenticatedSocket,
    roomId: string,
    roomType: string
  ): Promise<boolean> {
    const fullRoomId = `${roomType}:${roomId}`;

    // Check authorization
    const authorized = await this.checkRoomAuthorization(
      socket.user.id,
      roomId,
      roomType
    );

    if (!authorized) {
      socket.emit('error', {
        code: 'UNAUTHORIZED',
        message: `Not authorized to join room: ${fullRoomId}`,
      });
      return false;
    }

    // Join Socket.io room
    await socket.join(fullRoomId);
    socket.joinedRooms.add(fullRoomId);

    // Update room members in Redis
    await redisService.sadd(`room:${fullRoomId}:members`, socket.user.id);
    await redisService.expire(`room:${fullRoomId}:members`, this.ROOM_TTL);

    // Notify room members
    socket.to(fullRoomId).emit('room:member_joined', {
      roomId: fullRoomId,
      userId: socket.user.id,
      timestamp: new Date().toISOString(),
    });

    return true;
  }

  async leaveRoom(
    socket: AuthenticatedSocket,
    roomId: string,
    roomType: string
  ): Promise<void> {
    const fullRoomId = `${roomType}:${roomId}`;

    // Leave Socket.io room
    await socket.leave(fullRoomId);
    socket.joinedRooms.delete(fullRoomId);

    // Update room members in Redis
    await redisService.srem(`room:${fullRoomId}:members`, socket.user.id);

    // Notify room members
    socket.to(fullRoomId).emit('room:member_left', {
      roomId: fullRoomId,
      userId: socket.user.id,
      timestamp: new Date().toISOString(),
    });
  }

  async leaveAllRooms(socket: AuthenticatedSocket): Promise<void> {
    for (const roomId of socket.joinedRooms) {
      await socket.leave(roomId);
      await redisService.srem(`room:${roomId}:members`, socket.user.id);
    }
    socket.joinedRooms.clear();
  }

  async getRoomMembers(roomId: string): Promise<string[]> {
    return await redisService.smembers(`room:${roomId}:members`);
  }

  async isUserInRoom(userId: string, roomId: string): Promise<boolean> {
    return await redisService.sismember(`room:${roomId}:members`, userId);
  }

  async getRoomCount(roomId: string): Promise<number> {
    return await redisService.scard(`room:${roomId}:members`);
  }

  private async checkRoomAuthorization(
    userId: string,
    roomId: string,
    roomType: string
  ): Promise<boolean> {
    switch (roomType) {
      case 'conversation':
        // Check if user is participant in conversation
        return await this.checkConversationAccess(userId, roomId);

      case 'job':
        // Check if user owns the job
        return await this.checkJobAccess(userId, roomId);

      case 'team':
        // Check team membership
        return await this.checkTeamAccess(userId, roomId);

      case 'user':
        // Only allow joining own user room
        return userId === roomId;

      default:
        return false;
    }
  }

  private async checkConversationAccess(
    userId: string,
    conversationId: string
  ): Promise<boolean> {
    // Implementation would check database
    // For now, simplified check
    const cacheKey = `access:conv:${conversationId}:${userId}`;
    const cached = await redisService.get(cacheKey);

    if (cached !== null) {
      return cached === 'true';
    }

    // Check database and cache result
    // ... database check ...

    return true; // Simplified for example
  }

  private async checkJobAccess(
    userId: string,
    jobId: string
  ): Promise<boolean> {
    const cacheKey = `access:job:${jobId}:${userId}`;
    const cached = await redisService.get(cacheKey);

    if (cached !== null) {
      return cached === 'true';
    }

    return true; // Simplified for example
  }

  private async checkTeamAccess(
    userId: string,
    teamId: string
  ): Promise<boolean> {
    const cacheKey = `access:team:${teamId}:${userId}`;
    const cached = await redisService.get(cacheKey);

    if (cached !== null) {
      return cached === 'true';
    }

    return true; // Simplified for example
  }
}
```

---

## 3. Event System Design

### 3.1 Event Types

```typescript
// src/realtime/events/event-types.ts

// ============================================================
// CLIENT TO SERVER EVENTS
// ============================================================

export interface ClientToServerEvents {
  // Chat Events
  'chat:join': (data: JoinConversationPayload) => void;
  'chat:leave': (data: LeaveConversationPayload) => void;
  'chat:message': (data: SendMessagePayload) => void;
  'chat:typing': (data: TypingPayload) => void;
  'chat:stop_typing': (data: TypingPayload) => void;
  'chat:feedback': (data: MessageFeedbackPayload) => void;

  // Job Events
  'job:subscribe': (data: SubscribeJobPayload) => void;
  'job:unsubscribe': (data: UnsubscribeJobPayload) => void;
  'job:cancel': (data: CancelJobPayload) => void;

  // Presence Events
  'presence:status': (data: StatusUpdatePayload) => void;
  'presence:get_online': (data: GetOnlinePayload) => void;

  // Notification Events
  'notification:read': (data: NotificationReadPayload) => void;
  'notification:clear': () => void;
}

// ============================================================
// SERVER TO CLIENT EVENTS
// ============================================================

export interface ServerToClientEvents {
  // Connection Events
  'connect_error': (error: Error) => void;
  'error': (error: ErrorPayload) => void;

  // Chat Events
  'chat:joined': (data: ConversationJoinedPayload) => void;
  'chat:left': (data: ConversationLeftPayload) => void;
  'chat:message': (data: MessagePayload) => void;
  'chat:message_chunk': (data: MessageChunkPayload) => void;
  'chat:message_complete': (data: MessageCompletePayload) => void;
  'chat:typing': (data: UserTypingPayload) => void;
  'chat:stop_typing': (data: UserTypingPayload) => void;
  'chat:message_updated': (data: MessageUpdatedPayload) => void;

  // Job Events
  'job:subscribed': (data: JobSubscribedPayload) => void;
  'job:progress': (data: JobProgressPayload) => void;
  'job:step_started': (data: JobStepPayload) => void;
  'job:step_completed': (data: JobStepPayload) => void;
  'job:completed': (data: JobCompletedPayload) => void;
  'job:failed': (data: JobFailedPayload) => void;
  'job:cancelled': (data: JobCancelledPayload) => void;

  // Presence Events
  'presence:user_online': (data: UserPresencePayload) => void;
  'presence:user_offline': (data: UserPresencePayload) => void;
  'presence:status_changed': (data: UserStatusPayload) => void;
  'presence:online_users': (data: OnlineUsersPayload) => void;

  // Notification Events
  'notification:new': (data: NotificationPayload) => void;
  'notification:count': (data: NotificationCountPayload) => void;

  // Room Events
  'room:member_joined': (data: RoomMemberPayload) => void;
  'room:member_left': (data: RoomMemberPayload) => void;

  // System Events
  'system:maintenance': (data: MaintenancePayload) => void;
  'system:announcement': (data: AnnouncementPayload) => void;
}

// ============================================================
// PAYLOAD INTERFACES
// ============================================================

// Chat Payloads
export interface JoinConversationPayload {
  conversationId: string;
}

export interface LeaveConversationPayload {
  conversationId: string;
}

export interface SendMessagePayload {
  conversationId: string;
  content: string;
  parentMessageId?: string;
  attachments?: AttachmentPayload[];
  llmConfig?: LLMConfigPayload;
}

export interface AttachmentPayload {
  fileId: string;
  fileName: string;
  fileType: string;
  fileSize: number;
}

export interface LLMConfigPayload {
  provider?: string;
  model?: string;
  temperature?: number;
  maxTokens?: number;
}

export interface TypingPayload {
  conversationId: string;
}

export interface MessageFeedbackPayload {
  messageId: string;
  rating: number;
  feedback?: string;
}

export interface ConversationJoinedPayload {
  conversationId: string;
  participants: ParticipantInfo[];
  recentMessages: MessagePayload[];
}

export interface ConversationLeftPayload {
  conversationId: string;
}

export interface MessagePayload {
  id: string;
  conversationId: string;
  role: 'user' | 'assistant' | 'system';
  content: string;
  userId?: string;
  agentId?: string;
  llmProvider?: string;
  modelId?: string;
  status: string;
  createdAt: string;
  attachments?: AttachmentPayload[];
}

export interface MessageChunkPayload {
  messageId: string;
  conversationId: string;
  chunk: string;
  index: number;
}

export interface MessageCompletePayload {
  messageId: string;
  conversationId: string;
  totalTokens: number;
  cost: number;
  finishReason: string;
}

export interface UserTypingPayload {
  conversationId: string;
  userId: string;
  displayName: string;
  isAI?: boolean;
}

export interface MessageUpdatedPayload {
  messageId: string;
  conversationId: string;
  updates: Record<string, any>;
}

// Job Payloads
export interface SubscribeJobPayload {
  jobId: string;
}

export interface UnsubscribeJobPayload {
  jobId: string;
}

export interface CancelJobPayload {
  jobId: string;
}

export interface JobSubscribedPayload {
  jobId: string;
  currentStatus: string;
  progress: number;
  steps: JobStepInfo[];
}

export interface JobProgressPayload {
  jobId: string;
  progress: number;
  currentStep: string;
  message?: string;
}

export interface JobStepPayload {
  jobId: string;
  stepNumber: number;
  stepName: string;
  status: string;
  output?: any;
  tokensUsed?: number;
  cost?: number;
}

export interface JobCompletedPayload {
  jobId: string;
  result: any;
  totalTokens: number;
  totalCost: number;
  executionTimeMs: number;
}

export interface JobFailedPayload {
  jobId: string;
  error: string;
  errorCode?: string;
  failedStep?: string;
}

export interface JobCancelledPayload {
  jobId: string;
  cancelledAt: string;
}

export interface JobStepInfo {
  number: number;
  name: string;
  status: string;
}

// Presence Payloads
export interface StatusUpdatePayload {
  status: 'online' | 'away' | 'busy' | 'invisible';
}

export interface GetOnlinePayload {
  userIds?: string[];
  teamId?: string;
}

export interface UserPresencePayload {
  userId: string;
  status: string;
  lastSeen?: string;
}

export interface UserStatusPayload {
  userId: string;
  status: string;
  customStatus?: string;
}

export interface OnlineUsersPayload {
  users: UserPresencePayload[];
}

// Notification Payloads
export interface NotificationReadPayload {
  notificationId: string;
}

export interface NotificationPayload {
  id: string;
  type: string;
  title: string;
  message: string;
  actionUrl?: string;
  actionLabel?: string;
  createdAt: string;
  metadata?: Record<string, any>;
}

export interface NotificationCountPayload {
  unread: number;
  total: number;
}

// Room Payloads
export interface RoomMemberPayload {
  roomId: string;
  userId: string;
  timestamp: string;
}

// System Payloads
export interface MaintenancePayload {
  scheduled: boolean;
  startsAt: string;
  endsAt?: string;
  message: string;
}

export interface AnnouncementPayload {
  id: string;
  type: 'info' | 'warning' | 'error';
  title: string;
  message: string;
  dismissible: boolean;
}

// Error Payload
export interface ErrorPayload {
  code: string;
  message: string;
  details?: Record<string, any>;
}

// Helper Types
export interface ParticipantInfo {
  id: string;
  type: 'user' | 'agent';
  displayName: string;
  avatarUrl?: string;
  isOnline?: boolean;
}
```

### 3.2 Event Emitter Service

```typescript
// src/realtime/event-emitter.service.ts

import { Server } from 'socket.io';
import {
  ServerToClientEvents,
  MessagePayload,
  MessageChunkPayload,
  JobProgressPayload,
  NotificationPayload,
} from './events/event-types';

export class EventEmitterService {
  private io: Server;

  constructor(io: Server) {
    this.io = io;
  }

  // ==================== Chat Events ====================

  emitMessage(conversationId: string, message: MessagePayload): void {
    this.io.to(`conversation:${conversationId}`).emit('chat:message', message);
  }

  emitMessageChunk(
    conversationId: string,
    chunk: MessageChunkPayload
  ): void {
    this.io
      .to(`conversation:${conversationId}`)
      .emit('chat:message_chunk', chunk);
  }

  emitMessageComplete(
    conversationId: string,
    data: {
      messageId: string;
      totalTokens: number;
      cost: number;
      finishReason: string;
    }
  ): void {
    this.io.to(`conversation:${conversationId}`).emit('chat:message_complete', {
      ...data,
      conversationId,
    });
  }

  emitTyping(
    conversationId: string,
    userId: string,
    displayName: string,
    isAI: boolean = false
  ): void {
    this.io.to(`conversation:${conversationId}`).emit('chat:typing', {
      conversationId,
      userId,
      displayName,
      isAI,
    });
  }

  emitStopTyping(
    conversationId: string,
    userId: string,
    displayName: string
  ): void {
    this.io.to(`conversation:${conversationId}`).emit('chat:stop_typing', {
      conversationId,
      userId,
      displayName,
    });
  }

  // ==================== Job Events ====================

  emitJobProgress(jobId: string, progress: JobProgressPayload): void {
    this.io.to(`job:${jobId}`).emit('job:progress', progress);
  }

  emitJobStepStarted(
    jobId: string,
    step: {
      stepNumber: number;
      stepName: string;
    }
  ): void {
    this.io.to(`job:${jobId}`).emit('job:step_started', {
      jobId,
      ...step,
      status: 'started',
    });
  }

  emitJobStepCompleted(
    jobId: string,
    step: {
      stepNumber: number;
      stepName: string;
      output?: any;
      tokensUsed?: number;
      cost?: number;
    }
  ): void {
    this.io.to(`job:${jobId}`).emit('job:step_completed', {
      jobId,
      ...step,
      status: 'completed',
    });
  }

  emitJobCompleted(
    jobId: string,
    result: {
      result: any;
      totalTokens: number;
      totalCost: number;
      executionTimeMs: number;
    }
  ): void {
    this.io.to(`job:${jobId}`).emit('job:completed', {
      jobId,
      ...result,
    });
  }

  emitJobFailed(
    jobId: string,
    error: {
      error: string;
      errorCode?: string;
      failedStep?: string;
    }
  ): void {
    this.io.to(`job:${jobId}`).emit('job:failed', {
      jobId,
      ...error,
    });
  }

  emitJobCancelled(jobId: string): void {
    this.io.to(`job:${jobId}`).emit('job:cancelled', {
      jobId,
      cancelledAt: new Date().toISOString(),
    });
  }

  // ==================== Presence Events ====================

  emitUserOnline(userId: string, toRooms?: string[]): void {
    const payload = {
      userId,
      status: 'online',
    };

    if (toRooms && toRooms.length > 0) {
      toRooms.forEach((room) => {
        this.io.to(room).emit('presence:user_online', payload);
      });
    } else {
      this.io.emit('presence:user_online', payload);
    }
  }

  emitUserOffline(userId: string, lastSeen: string, toRooms?: string[]): void {
    const payload = {
      userId,
      status: 'offline',
      lastSeen,
    };

    if (toRooms && toRooms.length > 0) {
      toRooms.forEach((room) => {
        this.io.to(room).emit('presence:user_offline', payload);
      });
    } else {
      this.io.emit('presence:user_offline', payload);
    }
  }

  // ==================== Notification Events ====================

  emitNotification(userId: string, notification: NotificationPayload): void {
    this.io.to(`user:${userId}`).emit('notification:new', notification);
  }

  emitNotificationCount(
    userId: string,
    counts: { unread: number; total: number }
  ): void {
    this.io.to(`user:${userId}`).emit('notification:count', counts);
  }

  // ==================== System Events ====================

  emitMaintenance(data: {
    scheduled: boolean;
    startsAt: string;
    endsAt?: string;
    message: string;
  }): void {
    this.io.emit('system:maintenance', data);
  }

  emitAnnouncement(data: {
    id: string;
    type: 'info' | 'warning' | 'error';
    title: string;
    message: string;
    dismissible: boolean;
  }): void {
    this.io.emit('system:announcement', data);
  }
}
```

---

## 4. Room & Channel Management

### 4.1 Chat Handler

```typescript
// src/realtime/handlers/chat.handler.ts

import { Server } from 'socket.io';
import { AuthenticatedSocket } from '../socket-server';
import { RoomManager } from '../room-manager';
import { EventEmitterService } from '../event-emitter.service';
import { ChatService } from '../../services/chat.service';
import { AIService } from '../../services/ai.service';
import { logger } from '../../utils/logger';
import {
  SendMessagePayload,
  JoinConversationPayload,
  LeaveConversationPayload,
  TypingPayload,
  MessageFeedbackPayload,
} from '../events/event-types';

export class ChatHandler {
  private io: Server;
  private roomManager: RoomManager;
  private eventEmitter: EventEmitterService;
  private chatService: ChatService;
  private aiService: AIService;

  constructor(io: Server, roomManager: RoomManager) {
    this.io = io;
    this.roomManager = roomManager;
    this.eventEmitter = new EventEmitterService(io);
    this.chatService = new ChatService();
    this.aiService = new AIService();
  }

  async handleJoinConversation(
    socket: AuthenticatedSocket,
    data: JoinConversationPayload
  ): Promise<void> {
    const { conversationId } = data;
    const userId = socket.user.id;

    try {
      // Join the room
      const joined = await this.roomManager.joinRoom(
        socket,
        conversationId,
        'conversation'
      );

      if (!joined) {
        return;
      }

      // Get conversation data
      const conversation = await this.chatService.getConversation(
        conversationId,
        userId
      );

      // Get recent messages
      const recentMessages = await this.chatService.getRecentMessages(
        conversationId,
        50
      );

      // Get participants
      const participants = await this.chatService.getParticipants(
        conversationId
      );

      // Send joined confirmation with data
      socket.emit('chat:joined', {
        conversationId,
        participants,
        recentMessages,
      });

      logger.info(
        `User ${userId} joined conversation ${conversationId}`
      );
    } catch (error) {
      logger.error('Error joining conversation:', error);
      socket.emit('error', {
        code: 'JOIN_FAILED',
        message: 'Failed to join conversation',
      });
    }
  }

  async handleLeaveConversation(
    socket: AuthenticatedSocket,
    data: LeaveConversationPayload
  ): Promise<void> {
    const { conversationId } = data;

    await this.roomManager.leaveRoom(socket, conversationId, 'conversation');

    socket.emit('chat:left', { conversationId });

    logger.info(
      `User ${socket.user.id} left conversation ${conversationId}`
    );
  }

  async handleMessage(
    socket: AuthenticatedSocket,
    data: SendMessagePayload
  ): Promise<void> {
    const { conversationId, content, parentMessageId, attachments, llmConfig } =
      data;
    const userId = socket.user.id;

    try {
      // Create user message
      const userMessage = await this.chatService.createMessage({
        conversationId,
        userId,
        role: 'user',
        content,
        parentMessageId,
        attachments,
      });

      // Emit user message to all participants
      this.eventEmitter.emitMessage(conversationId, {
        id: userMessage.id,
        conversationId,
        role: 'user',
        content,
        userId,
        status: 'completed',
        createdAt: userMessage.createdAt.toISOString(),
        attachments,
      });

      // Get conversation context for AI
      const context = await this.chatService.buildContext(conversationId);

      // Create pending AI message
      const aiMessage = await this.chatService.createMessage({
        conversationId,
        role: 'assistant',
        content: '',
        status: 'pending',
        llmProvider: llmConfig?.provider,
        modelId: llmConfig?.model,
      });

      // Emit AI typing indicator
      this.eventEmitter.emitTyping(
        conversationId,
        aiMessage.id,
        'AI Assistant',
        true
      );

      // Start streaming AI response
      let fullContent = '';
      let chunkIndex = 0;

      await this.aiService.streamChat(
        context.messages,
        {
          provider: llmConfig?.provider,
          model: llmConfig?.model,
          temperature: llmConfig?.temperature,
          maxTokens: llmConfig?.maxTokens,
        },
        {
          onChunk: (chunk: string) => {
            fullContent += chunk;
            this.eventEmitter.emitMessageChunk(conversationId, {
              messageId: aiMessage.id,
              conversationId,
              chunk,
              index: chunkIndex++,
            });
          },
          onComplete: async (result: any) => {
            // Stop typing indicator
            this.eventEmitter.emitStopTyping(
              conversationId,
              aiMessage.id,
              'AI Assistant'
            );

            // Update message with full content
            await this.chatService.updateMessage(aiMessage.id, {
              content: fullContent,
              status: 'completed',
              promptTokens: result.usage.promptTokens,
              completionTokens: result.usage.completionTokens,
              totalTokens: result.usage.totalTokens,
              cost: result.cost,
            });

            // Emit completion
            this.eventEmitter.emitMessageComplete(conversationId, {
              messageId: aiMessage.id,
              totalTokens: result.usage.totalTokens,
              cost: result.cost,
              finishReason: result.finishReason,
            });
          },
          onError: async (error: Error) => {
            // Stop typing indicator
            this.eventEmitter.emitStopTyping(
              conversationId,
              aiMessage.id,
              'AI Assistant'
            );

            // Update message with error
            await this.chatService.updateMessage(aiMessage.id, {
              status: 'failed',
              content: 'An error occurred while generating the response.',
            });

            socket.emit('error', {
              code: 'AI_ERROR',
              message: error.message,
            });
          },
        }
      );
    } catch (error) {
      logger.error('Error handling message:', error);
      socket.emit('error', {
        code: 'MESSAGE_FAILED',
        message: 'Failed to process message',
      });
    }
  }

  async handleTyping(
    socket: AuthenticatedSocket,
    data: TypingPayload
  ): Promise<void> {
    const { conversationId } = data;
    const userId = socket.user.id;

    // Broadcast typing indicator to other participants
    socket.to(`conversation:${conversationId}`).emit('chat:typing', {
      conversationId,
      userId,
      displayName: socket.user.email.split('@')[0], // Simplified
      isAI: false,
    });
  }

  async handleStopTyping(
    socket: AuthenticatedSocket,
    data: TypingPayload
  ): Promise<void> {
    const { conversationId } = data;
    const userId = socket.user.id;

    socket.to(`conversation:${conversationId}`).emit('chat:stop_typing', {
      conversationId,
      userId,
      displayName: socket.user.email.split('@')[0],
    });
  }

  async handleFeedback(
    socket: AuthenticatedSocket,
    data: MessageFeedbackPayload
  ): Promise<void> {
    const { messageId, rating, feedback } = data;
    const userId = socket.user.id;

    try {
      await this.chatService.addMessageFeedback(messageId, userId, {
        rating,
        feedback,
      });

      socket.emit('chat:message_updated', {
        messageId,
        conversationId: '', // Would be retrieved from message
        updates: { rating, feedback },
      });
    } catch (error) {
      logger.error('Error handling feedback:', error);
      socket.emit('error', {
        code: 'FEEDBACK_FAILED',
        message: 'Failed to save feedback',
      });
    }
  }
}
```

### 4.2 Job Handler

```typescript
// src/realtime/handlers/job.handler.ts

import { Server } from 'socket.io';
import { AuthenticatedSocket } from '../socket-server';
import { RoomManager } from '../room-manager';
import { EventEmitterService } from '../event-emitter.service';
import { SolutionJobService } from '../../services/solution-job.service';
import { logger } from '../../utils/logger';
import {
  SubscribeJobPayload,
  UnsubscribeJobPayload,
  CancelJobPayload,
} from '../events/event-types';

export class JobHandler {
  private io: Server;
  private roomManager: RoomManager;
  private eventEmitter: EventEmitterService;
  private jobService: SolutionJobService;

  constructor(io: Server, roomManager: RoomManager) {
    this.io = io;
    this.roomManager = roomManager;
    this.eventEmitter = new EventEmitterService(io);
    this.jobService = new SolutionJobService();
  }

  async handleSubscribe(
    socket: AuthenticatedSocket,
    data: SubscribeJobPayload
  ): Promise<void> {
    const { jobId } = data;
    const userId = socket.user.id;

    try {
      // Verify job ownership
      const job = await this.jobService.getJob(jobId);

      if (!job) {
        socket.emit('error', {
          code: 'JOB_NOT_FOUND',
          message: 'Job not found',
        });
        return;
      }

      if (job.userId !== userId) {
        socket.emit('error', {
          code: 'UNAUTHORIZED',
          message: 'Not authorized to view this job',
        });
        return;
      }

      // Join job room
      const joined = await this.roomManager.joinRoom(socket, jobId, 'job');

      if (!joined) {
        return;
      }

      // Get current job status
      const steps = await this.jobService.getJobSteps(jobId);

      socket.emit('job:subscribed', {
        jobId,
        currentStatus: job.status,
        progress: job.progress,
        steps: steps.map((s) => ({
          number: s.stepNumber,
          name: s.name,
          status: s.status,
        })),
      });

      logger.info(`User ${userId} subscribed to job ${jobId}`);
    } catch (error) {
      logger.error('Error subscribing to job:', error);
      socket.emit('error', {
        code: 'SUBSCRIBE_FAILED',
        message: 'Failed to subscribe to job',
      });
    }
  }

  async handleUnsubscribe(
    socket: AuthenticatedSocket,
    data: UnsubscribeJobPayload
  ): Promise<void> {
    const { jobId } = data;

    await this.roomManager.leaveRoom(socket, jobId, 'job');

    logger.info(`User ${socket.user.id} unsubscribed from job ${jobId}`);
  }

  async handleCancel(
    socket: AuthenticatedSocket,
    data: CancelJobPayload
  ): Promise<void> {
    const { jobId } = data;
    const userId = socket.user.id;

    try {
      // Verify ownership and cancel
      const cancelled = await this.jobService.cancelJob(jobId, userId);

      if (!cancelled) {
        socket.emit('error', {
          code: 'CANCEL_FAILED',
          message: 'Failed to cancel job',
        });
        return;
      }

      // Emit cancellation to all subscribers
      this.eventEmitter.emitJobCancelled(jobId);

      logger.info(`User ${userId} cancelled job ${jobId}`);
    } catch (error) {
      logger.error('Error cancelling job:', error);
      socket.emit('error', {
        code: 'CANCEL_FAILED',
        message: 'Failed to cancel job',
      });
    }
  }

  // Called by the solution processing service to emit updates
  emitJobUpdate(
    jobId: string,
    update: {
      type: 'progress' | 'step_started' | 'step_completed' | 'completed' | 'failed';
      data: any;
    }
  ): void {
    switch (update.type) {
      case 'progress':
        this.eventEmitter.emitJobProgress(jobId, update.data);
        break;
      case 'step_started':
        this.eventEmitter.emitJobStepStarted(jobId, update.data);
        break;
      case 'step_completed':
        this.eventEmitter.emitJobStepCompleted(jobId, update.data);
        break;
      case 'completed':
        this.eventEmitter.emitJobCompleted(jobId, update.data);
        break;
      case 'failed':
        this.eventEmitter.emitJobFailed(jobId, update.data);
        break;
    }
  }
}
```

---

## 5. Message Streaming

### 5.1 Streaming Service

```typescript
// src/services/streaming.service.ts

import { EventEmitter } from 'events';
import { EventEmitterService } from '../realtime/event-emitter.service';

export interface StreamCallbacks {
  onChunk: (chunk: string) => void;
  onComplete: (result: StreamResult) => void;
  onError: (error: Error) => void;
}

export interface StreamResult {
  content: string;
  usage: {
    promptTokens: number;
    completionTokens: number;
    totalTokens: number;
  };
  cost: number;
  finishReason: string;
}

export class StreamingService extends EventEmitter {
  private activeStreams: Map<string, AbortController> = new Map();

  constructor() {
    super();
  }

  createStream(streamId: string): AbortController {
    const controller = new AbortController();
    this.activeStreams.set(streamId, controller);
    return controller;
  }

  cancelStream(streamId: string): boolean {
    const controller = this.activeStreams.get(streamId);
    if (controller) {
      controller.abort();
      this.activeStreams.delete(streamId);
      return true;
    }
    return false;
  }

  isStreamActive(streamId: string): boolean {
    return this.activeStreams.has(streamId);
  }

  completeStream(streamId: string): void {
    this.activeStreams.delete(streamId);
  }
}

export class ChatStreamProcessor {
  private eventEmitter: EventEmitterService;
  private streamingService: StreamingService;

  constructor(
    eventEmitter: EventEmitterService,
    streamingService: StreamingService
  ) {
    this.eventEmitter = eventEmitter;
    this.streamingService = streamingService;
  }

  async processStream(
    conversationId: string,
    messageId: string,
    stream: AsyncGenerator<string, void, unknown>,
    callbacks?: Partial<StreamCallbacks>
  ): Promise<StreamResult> {
    const controller = this.streamingService.createStream(messageId);
    let fullContent = '';
    let chunkIndex = 0;

    try {
      for await (const chunk of stream) {
        // Check if cancelled
        if (controller.signal.aborted) {
          throw new Error('Stream cancelled');
        }

        fullContent += chunk;

        // Emit chunk to clients
        this.eventEmitter.emitMessageChunk(conversationId, {
          messageId,
          conversationId,
          chunk,
          index: chunkIndex++,
        });

        // Call callback if provided
        callbacks?.onChunk?.(chunk);
      }

      // Calculate final result (these would come from the LLM response)
      const result: StreamResult = {
        content: fullContent,
        usage: {
          promptTokens: 0, // Would be from actual response
          completionTokens: this.estimateTokens(fullContent),
          totalTokens: 0,
        },
        cost: 0,
        finishReason: 'stop',
      };

      // Emit completion
      this.eventEmitter.emitMessageComplete(conversationId, {
        messageId,
        totalTokens: result.usage.totalTokens,
        cost: result.cost,
        finishReason: result.finishReason,
      });

      callbacks?.onComplete?.(result);

      return result;
    } catch (error) {
      callbacks?.onError?.(error as Error);
      throw error;
    } finally {
      this.streamingService.completeStream(messageId);
    }
  }

  private estimateTokens(text: string): number {
    // Rough estimation: ~4 characters per token
    return Math.ceil(text.length / 4);
  }
}
```

### 5.2 Multi-LLM Streaming

```typescript
// src/services/multi-llm-streaming.service.ts

import { EventEmitterService } from '../realtime/event-emitter.service';
import { LLMProviderFactory } from '../providers/factory';

interface LLMStreamConfig {
  provider: string;
  model: string;
  label: string;
}

interface MultiLLMStreamResult {
  streams: Map<string, string>;
  metadata: Map<string, any>;
}

export class MultiLLMStreamingService {
  private eventEmitter: EventEmitterService;
  private providerFactory: LLMProviderFactory;

  constructor(eventEmitter: EventEmitterService) {
    this.eventEmitter = eventEmitter;
    this.providerFactory = new LLMProviderFactory();
  }

  async streamMultipleLLMs(
    conversationId: string,
    messages: any[],
    configs: LLMStreamConfig[],
    onAllComplete?: (results: MultiLLMStreamResult) => void
  ): Promise<void> {
    const streams = new Map<string, string>();
    const metadata = new Map<string, any>();
    const completedCount = { value: 0 };

    // Start all streams in parallel
    const streamPromises = configs.map(async (config) => {
      const provider = this.providerFactory.getProvider(config.provider);
      const messageId = `${conversationId}_${config.provider}_${config.model}`;

      let fullContent = '';
      let chunkIndex = 0;

      try {
        const stream = await provider.stream(messages, {
          model: config.model,
          temperature: 0.7,
        });

        for await (const chunk of stream) {
          fullContent += chunk;

          // Emit chunk with provider identifier
          this.eventEmitter.emitMessageChunk(conversationId, {
            messageId,
            conversationId,
            chunk,
            index: chunkIndex++,
          });
        }

        streams.set(config.label, fullContent);
        metadata.set(config.label, {
          provider: config.provider,
          model: config.model,
          tokenCount: Math.ceil(fullContent.length / 4),
        });

        // Emit individual completion
        this.eventEmitter.emitMessageComplete(conversationId, {
          messageId,
          totalTokens: Math.ceil(fullContent.length / 4),
          cost: 0, // Would calculate based on provider pricing
          finishReason: 'stop',
        });
      } catch (error) {
        streams.set(config.label, `Error: ${(error as Error).message}`);
        metadata.set(config.label, { error: true });
      }

      completedCount.value++;

      // Check if all streams completed
      if (completedCount.value === configs.length && onAllComplete) {
        onAllComplete({ streams, metadata });
      }
    });

    await Promise.all(streamPromises);
  }
}
```

---

## 6. Presence & Status Management

### 6.1 Presence Handler

```typescript
// src/realtime/handlers/presence.handler.ts

import { Server } from 'socket.io';
import { AuthenticatedSocket } from '../socket-server';
import { EventEmitterService } from '../event-emitter.service';
import { redisService } from '../../services/redis.service';
import { logger } from '../../utils/logger';
import {
  StatusUpdatePayload,
  GetOnlinePayload,
  UserPresencePayload,
} from '../events/event-types';

interface UserPresenceData {
  status: string;
  lastSeen: string;
  socketIds: string[];
  deviceInfo?: {
    type: string;
    name: string;
  };
}

export class PresenceHandler {
  private io: Server;
  private eventEmitter: EventEmitterService;
  private readonly PRESENCE_TTL = 5 * 60; // 5 minutes
  private readonly HEARTBEAT_INTERVAL = 30000; // 30 seconds

  constructor(io: Server) {
    this.io = io;
    this.eventEmitter = new EventEmitterService(io);
  }

  async handleConnect(socket: AuthenticatedSocket): Promise<void> {
    const userId = socket.user.id;
    const socketId = socket.id;

    try {
      // Get or create presence data
      const presenceKey = `presence:${userId}`;
      let presence = await redisService.get<UserPresenceData>(presenceKey);

      const wasOffline = !presence || presence.socketIds.length === 0;

      if (!presence) {
        presence = {
          status: 'online',
          lastSeen: new Date().toISOString(),
          socketIds: [],
        };
      }

      // Add socket ID
      if (!presence.socketIds.includes(socketId)) {
        presence.socketIds.push(socketId);
      }

      presence.status = 'online';
      presence.lastSeen = new Date().toISOString();

      // Save presence
      await redisService.set(presenceKey, presence, this.PRESENCE_TTL);

      // If user was offline, broadcast online status
      if (wasOffline) {
        await this.broadcastPresenceChange(userId, 'online');
      }

      // Start heartbeat
      this.startHeartbeat(socket);

      logger.info(`User ${userId} presence updated: online`);
    } catch (error) {
      logger.error('Error handling presence connect:', error);
    }
  }

  async handleDisconnect(socket: AuthenticatedSocket): Promise<void> {
    const userId = socket.user.id;
    const socketId = socket.id;

    try {
      const presenceKey = `presence:${userId}`;
      const presence = await redisService.get<UserPresenceData>(presenceKey);

      if (presence) {
        // Remove this socket ID
        presence.socketIds = presence.socketIds.filter((id) => id !== socketId);
        presence.lastSeen = new Date().toISOString();

        if (presence.socketIds.length === 0) {
          // No more connections, user is offline
          presence.status = 'offline';
          await this.broadcastPresenceChange(
            userId,
            'offline',
            presence.lastSeen
          );
        }

        await redisService.set(presenceKey, presence, this.PRESENCE_TTL);
      }

      logger.info(`User ${userId} socket ${socketId} disconnected`);
    } catch (error) {
      logger.error('Error handling presence disconnect:', error);
    }
  }

  async handleStatusUpdate(
    socket: AuthenticatedSocket,
    data: StatusUpdatePayload
  ): Promise<void> {
    const userId = socket.user.id;
    const { status } = data;

    try {
      const presenceKey = `presence:${userId}`;
      const presence = await redisService.get<UserPresenceData>(presenceKey);

      if (presence) {
        presence.status = status;
        presence.lastSeen = new Date().toISOString();

        await redisService.set(presenceKey, presence, this.PRESENCE_TTL);

        // Broadcast status change
        await this.broadcastStatusChange(userId, status);
      }

      logger.info(`User ${userId} status updated to: ${status}`);
    } catch (error) {
      logger.error('Error updating status:', error);
      socket.emit('error', {
        code: 'STATUS_UPDATE_FAILED',
        message: 'Failed to update status',
      });
    }
  }

  async handleGetOnline(
    socket: AuthenticatedSocket,
    data: GetOnlinePayload
  ): Promise<void> {
    const { userIds, teamId } = data;

    try {
      let targetUserIds: string[] = [];

      if (userIds && userIds.length > 0) {
        targetUserIds = userIds;
      } else if (teamId) {
        // Get team members
        // Implementation would fetch from database
        targetUserIds = []; // Placeholder
      }

      const onlineUsers: UserPresencePayload[] = [];

      for (const userId of targetUserIds) {
        const presence = await redisService.get<UserPresenceData>(
          `presence:${userId}`
        );

        onlineUsers.push({
          userId,
          status: presence?.status || 'offline',
          lastSeen: presence?.lastSeen,
        });
      }

      socket.emit('presence:online_users', { users: onlineUsers });
    } catch (error) {
      logger.error('Error getting online users:', error);
      socket.emit('error', {
        code: 'GET_ONLINE_FAILED',
        message: 'Failed to get online users',
      });
    }
  }

  private startHeartbeat(socket: AuthenticatedSocket): void {
    const userId = socket.user.id;

    const heartbeatInterval = setInterval(async () => {
      if (!socket.connected) {
        clearInterval(heartbeatInterval);
        return;
      }

      // Update presence TTL
      const presenceKey = `presence:${userId}`;
      await redisService.expire(presenceKey, this.PRESENCE_TTL);
    }, this.HEARTBEAT_INTERVAL);

    socket.on('disconnect', () => {
      clearInterval(heartbeatInterval);
    });
  }

  private async broadcastPresenceChange(
    userId: string,
    status: 'online' | 'offline',
    lastSeen?: string
  ): Promise<void> {
    // Get user's contacts/team members who should be notified
    // For now, broadcast to all (in production, filter by relationships)

    if (status === 'online') {
      this.eventEmitter.emitUserOnline(userId);
    } else {
      this.eventEmitter.emitUserOffline(
        userId,
        lastSeen || new Date().toISOString()
      );
    }
  }

  private async broadcastStatusChange(
    userId: string,
    status: string
  ): Promise<void> {
    // Emit status change to relevant users
    this.io.emit('presence:status_changed', {
      userId,
      status,
    });
  }

  // Utility methods for external use

  async isUserOnline(userId: string): Promise<boolean> {
    const presence = await redisService.get<UserPresenceData>(
      `presence:${userId}`
    );
    return presence?.socketIds?.length > 0;
  }

  async getUserStatus(userId: string): Promise<string> {
    const presence = await redisService.get<UserPresenceData>(
      `presence:${userId}`
    );
    return presence?.status || 'offline';
  }

  async getOnlineUserIds(): Promise<string[]> {
    // This would use Redis SCAN in production
    // Simplified for example
    return [];
  }
}
```

---

## 7. Notification System

### 7.1 Notification Handler

```typescript
// src/realtime/handlers/notification.handler.ts

import { Server } from 'socket.io';
import { AuthenticatedSocket } from '../socket-server';
import { EventEmitterService } from '../event-emitter.service';
import { NotificationService } from '../../services/notification.service';
import { logger } from '../../utils/logger';
import { NotificationReadPayload } from '../events/event-types';

export class NotificationHandler {
  private io: Server;
  private eventEmitter: EventEmitterService;
  private notificationService: NotificationService;

  constructor(io: Server) {
    this.io = io;
    this.eventEmitter = new EventEmitterService(io);
    this.notificationService = new NotificationService();
  }

  async handleMarkRead(
    socket: AuthenticatedSocket,
    data: NotificationReadPayload
  ): Promise<void> {
    const userId = socket.user.id;
    const { notificationId } = data;

    try {
      await this.notificationService.markAsRead(notificationId, userId);

      // Get updated counts
      const counts = await this.notificationService.getCounts(userId);
      this.eventEmitter.emitNotificationCount(userId, counts);

      logger.info(`Notification ${notificationId} marked as read`);
    } catch (error) {
      logger.error('Error marking notification as read:', error);
      socket.emit('error', {
        code: 'NOTIFICATION_READ_FAILED',
        message: 'Failed to mark notification as read',
      });
    }
  }

  async handleClearAll(socket: AuthenticatedSocket): Promise<void> {
    const userId = socket.user.id;

    try {
      await this.notificationService.clearAll(userId);

      this.eventEmitter.emitNotificationCount(userId, {
        unread: 0,
        total: 0,
      });

      logger.info(`All notifications cleared for user ${userId}`);
    } catch (error) {
      logger.error('Error clearing notifications:', error);
      socket.emit('error', {
        code: 'NOTIFICATION_CLEAR_FAILED',
        message: 'Failed to clear notifications',
      });
    }
  }

  // Called by other services to send notifications
  async sendNotification(
    userId: string,
    notification: {
      type: string;
      title: string;
      message: string;
      actionUrl?: string;
      actionLabel?: string;
      metadata?: Record<string, any>;
    }
  ): Promise<void> {
    try {
      // Save notification to database
      const saved = await this.notificationService.create({
        userId,
        ...notification,
      });

      // Emit to user's socket
      this.eventEmitter.emitNotification(userId, {
        id: saved.id,
        type: notification.type,
        title: notification.title,
        message: notification.message,
        actionUrl: notification.actionUrl,
        actionLabel: notification.actionLabel,
        createdAt: saved.createdAt.toISOString(),
        metadata: notification.metadata,
      });

      // Update unread count
      const counts = await this.notificationService.getCounts(userId);
      this.eventEmitter.emitNotificationCount(userId, counts);

      logger.info(`Notification sent to user ${userId}: ${notification.title}`);
    } catch (error) {
      logger.error('Error sending notification:', error);
    }
  }

  // Batch send notifications
  async sendBulkNotifications(
    notifications: Array<{
      userId: string;
      type: string;
      title: string;
      message: string;
    }>
  ): Promise<void> {
    const promises = notifications.map((n) =>
      this.sendNotification(n.userId, n)
    );

    await Promise.allSettled(promises);
  }
}
```

### 7.2 Notification Service

```typescript
// src/services/notification.service.ts

import { PrismaClient, Notification, NotificationType } from '@prisma/client';

const prisma = new PrismaClient();

export class NotificationService {
  async create(data: {
    userId: string;
    type: string;
    title: string;
    message: string;
    actionUrl?: string;
    actionLabel?: string;
    metadata?: Record<string, any>;
    expiresAt?: Date;
  }): Promise<Notification> {
    return prisma.notification.create({
      data: {
        userId: data.userId,
        type: data.type as NotificationType,
        title: data.title,
        message: data.message,
        actionUrl: data.actionUrl,
        actionLabel: data.actionLabel,
        metadata: data.metadata,
        expiresAt: data.expiresAt,
      },
    });
  }

  async getByUser(
    userId: string,
    options: {
      limit?: number;
      offset?: number;
      unreadOnly?: boolean;
    } = {}
  ): Promise<Notification[]> {
    const { limit = 50, offset = 0, unreadOnly = false } = options;

    return prisma.notification.findMany({
      where: {
        userId,
        ...(unreadOnly && { isRead: false }),
        OR: [
          { expiresAt: null },
          { expiresAt: { gt: new Date() } },
        ],
      },
      orderBy: { createdAt: 'desc' },
      take: limit,
      skip: offset,
    });
  }

  async markAsRead(notificationId: string, userId: string): Promise<void> {
    await prisma.notification.updateMany({
      where: {
        id: notificationId,
        userId,
      },
      data: {
        isRead: true,
        readAt: new Date(),
      },
    });
  }

  async markAllAsRead(userId: string): Promise<void> {
    await prisma.notification.updateMany({
      where: {
        userId,
        isRead: false,
      },
      data: {
        isRead: true,
        readAt: new Date(),
      },
    });
  }

  async clearAll(userId: string): Promise<void> {
    // Soft delete or hard delete based on requirements
    await prisma.notification.deleteMany({
      where: { userId },
    });
  }

  async getCounts(userId: string): Promise<{ unread: number; total: number }> {
    const [unread, total] = await Promise.all([
      prisma.notification.count({
        where: {
          userId,
          isRead: false,
          OR: [
            { expiresAt: null },
            { expiresAt: { gt: new Date() } },
          ],
        },
      }),
      prisma.notification.count({
        where: {
          userId,
          OR: [
            { expiresAt: null },
            { expiresAt: { gt: new Date() } },
          ],
        },
      }),
    ]);

    return { unread, total };
  }

  async delete(notificationId: string, userId: string): Promise<void> {
    await prisma.notification.deleteMany({
      where: {
        id: notificationId,
        userId,
      },
    });
  }
}
```

---

## 8. Scaling & High Availability

### 8.1 Nginx WebSocket Configuration

```nginx
# /etc/nginx/conf.d/websocket.conf

upstream socket_servers {
    # Sticky sessions based on client IP
    ip_hash;

    server 127.0.0.1:3001 weight=1;
    server 127.0.0.1:3002 weight=1;
    server 127.0.0.1:3003 weight=1;

    keepalive 64;
}

map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}

server {
    listen 443 ssl http2;
    server_name socket.multinotes.com;

    ssl_certificate /etc/letsencrypt/live/multinotes.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/multinotes.com/privkey.pem;

    # WebSocket location
    location /socket.io/ {
        proxy_pass http://socket_servers;

        # WebSocket headers
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        # Standard proxy headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts for WebSocket
        proxy_connect_timeout 7d;
        proxy_send_timeout 7d;
        proxy_read_timeout 7d;

        # Buffering
        proxy_buffering off;
        proxy_cache off;

        # Keep connections alive
        proxy_socket_keepalive on;
    }

    # Health check endpoint
    location /health {
        proxy_pass http://socket_servers;
        proxy_http_version 1.1;
    }
}
```

### 8.2 Redis Adapter Configuration

```typescript
// src/realtime/redis-adapter.ts

import { Server } from 'socket.io';
import { createAdapter } from '@socket.io/redis-adapter';
import { createClient, RedisClientType } from 'redis';
import { createShardedAdapter } from '@socket.io/redis-adapter';

export async function setupRedisAdapter(io: Server): Promise<void> {
  const pubClient: RedisClientType = createClient({
    url: process.env.REDIS_URL,
    socket: {
      reconnectStrategy: (retries) => {
        if (retries > 10) {
          return new Error('Redis connection failed');
        }
        return Math.min(retries * 100, 3000);
      },
    },
  });

  const subClient = pubClient.duplicate();

  pubClient.on('error', (err) => {
    console.error('Redis Pub Client Error:', err);
  });

  subClient.on('error', (err) => {
    console.error('Redis Sub Client Error:', err);
  });

  await Promise.all([pubClient.connect(), subClient.connect()]);

  io.adapter(createAdapter(pubClient, subClient, {
    key: 'socket.io',
    requestsTimeout: 5000,
  }));

  console.log('Socket.io Redis adapter initialized');
}

// For horizontal scaling with Redis Cluster
export async function setupClusterAdapter(io: Server): Promise<void> {
  const pubClient = createClient({
    url: process.env.REDIS_CLUSTER_URL,
  });

  const subClient = pubClient.duplicate();

  await Promise.all([pubClient.connect(), subClient.connect()]);

  io.adapter(createShardedAdapter(pubClient, subClient, {
    subscriptionMode: 'dynamic',
  }));

  console.log('Socket.io Redis Cluster adapter initialized');
}
```

### 8.3 PM2 Cluster Configuration

```javascript
// ecosystem.config.js

module.exports = {
  apps: [
    {
      name: 'socket-server',
      script: './dist/server.js',
      instances: 3,
      exec_mode: 'cluster',
      env: {
        NODE_ENV: 'production',
        PORT: 3001,
      },
      increment_var: 'PORT',
      env_production: {
        NODE_ENV: 'production',
      },
      max_memory_restart: '1G',
      error_file: '/var/log/multinotes/socket-error.log',
      out_file: '/var/log/multinotes/socket-out.log',
      merge_logs: true,
      time: true,
      watch: false,
      autorestart: true,
      max_restarts: 10,
      restart_delay: 4000,
    },
  ],
};
```

---

## 9. Client Integration

### 9.1 React Socket Hook

```typescript
// src/hooks/useSocket.ts

import { useEffect, useRef, useCallback, useState } from 'react';
import { io, Socket } from 'socket.io-client';
import { useAuthStore } from '../stores/auth-store';

interface UseSocketOptions {
  autoConnect?: boolean;
  onConnect?: () => void;
  onDisconnect?: (reason: string) => void;
  onError?: (error: Error) => void;
}

interface UseSocketReturn {
  socket: Socket | null;
  isConnected: boolean;
  connect: () => void;
  disconnect: () => void;
  emit: (event: string, data?: any) => void;
  on: (event: string, callback: (...args: any[]) => void) => void;
  off: (event: string, callback?: (...args: any[]) => void) => void;
}

export function useSocket(options: UseSocketOptions = {}): UseSocketReturn {
  const { autoConnect = true, onConnect, onDisconnect, onError } = options;

  const socketRef = useRef<Socket | null>(null);
  const [isConnected, setIsConnected] = useState(false);
  const { accessToken } = useAuthStore();

  const connect = useCallback(() => {
    if (socketRef.current?.connected || !accessToken) {
      return;
    }

    const socket = io(process.env.NEXT_PUBLIC_SOCKET_URL || '', {
      auth: { token: accessToken },
      transports: ['websocket', 'polling'],
      reconnection: true,
      reconnectionAttempts: 5,
      reconnectionDelay: 1000,
      reconnectionDelayMax: 5000,
      timeout: 20000,
    });

    socket.on('connect', () => {
      setIsConnected(true);
      onConnect?.();
    });

    socket.on('disconnect', (reason) => {
      setIsConnected(false);
      onDisconnect?.(reason);
    });

    socket.on('connect_error', (error) => {
      onError?.(error);
    });

    socketRef.current = socket;
  }, [accessToken, onConnect, onDisconnect, onError]);

  const disconnect = useCallback(() => {
    if (socketRef.current) {
      socketRef.current.disconnect();
      socketRef.current = null;
      setIsConnected(false);
    }
  }, []);

  const emit = useCallback((event: string, data?: any) => {
    if (socketRef.current?.connected) {
      socketRef.current.emit(event, data);
    }
  }, []);

  const on = useCallback((event: string, callback: (...args: any[]) => void) => {
    socketRef.current?.on(event, callback);
  }, []);

  const off = useCallback((event: string, callback?: (...args: any[]) => void) => {
    if (callback) {
      socketRef.current?.off(event, callback);
    } else {
      socketRef.current?.off(event);
    }
  }, []);

  useEffect(() => {
    if (autoConnect && accessToken) {
      connect();
    }

    return () => {
      disconnect();
    };
  }, [autoConnect, accessToken, connect, disconnect]);

  return {
    socket: socketRef.current,
    isConnected,
    connect,
    disconnect,
    emit,
    on,
    off,
  };
}
```

### 9.2 Chat Socket Hook

```typescript
// src/hooks/useChatSocket.ts

import { useEffect, useCallback, useRef } from 'react';
import { useSocket } from './useSocket';
import { useChatStore } from '../stores/chat-store';
import type {
  MessagePayload,
  MessageChunkPayload,
  MessageCompletePayload,
  UserTypingPayload,
} from '../types/socket-events';

interface UseChatSocketOptions {
  conversationId: string;
  onMessage?: (message: MessagePayload) => void;
  onTyping?: (data: UserTypingPayload) => void;
}

export function useChatSocket(options: UseChatSocketOptions) {
  const { conversationId, onMessage, onTyping } = options;
  const { socket, isConnected, emit, on, off } = useSocket();
  const {
    addMessage,
    updateMessageContent,
    completeMessage,
    setTypingUsers,
  } = useChatStore();

  const streamBufferRef = useRef<Map<string, string>>(new Map());

  // Join conversation
  useEffect(() => {
    if (isConnected && conversationId) {
      emit('chat:join', { conversationId });

      return () => {
        emit('chat:leave', { conversationId });
      };
    }
  }, [isConnected, conversationId, emit]);

  // Handle incoming messages
  useEffect(() => {
    const handleMessage = (message: MessagePayload) => {
      addMessage(message);
      onMessage?.(message);
    };

    const handleChunk = (data: MessageChunkPayload) => {
      const { messageId, chunk } = data;

      // Buffer chunks
      const current = streamBufferRef.current.get(messageId) || '';
      streamBufferRef.current.set(messageId, current + chunk);

      // Update message content
      updateMessageContent(messageId, streamBufferRef.current.get(messageId)!);
    };

    const handleComplete = (data: MessageCompletePayload) => {
      const { messageId, totalTokens, cost } = data;

      // Clear buffer
      streamBufferRef.current.delete(messageId);

      // Complete message
      completeMessage(messageId, { totalTokens, cost });
    };

    const handleTyping = (data: UserTypingPayload) => {
      setTypingUsers(data.conversationId, (prev) => {
        if (!prev.includes(data.userId)) {
          return [...prev, data.userId];
        }
        return prev;
      });
      onTyping?.(data);
    };

    const handleStopTyping = (data: UserTypingPayload) => {
      setTypingUsers(data.conversationId, (prev) =>
        prev.filter((id) => id !== data.userId)
      );
    };

    on('chat:message', handleMessage);
    on('chat:message_chunk', handleChunk);
    on('chat:message_complete', handleComplete);
    on('chat:typing', handleTyping);
    on('chat:stop_typing', handleStopTyping);

    return () => {
      off('chat:message', handleMessage);
      off('chat:message_chunk', handleChunk);
      off('chat:message_complete', handleComplete);
      off('chat:typing', handleTyping);
      off('chat:stop_typing', handleStopTyping);
    };
  }, [on, off, addMessage, updateMessageContent, completeMessage, setTypingUsers, onMessage, onTyping]);

  // Send message
  const sendMessage = useCallback(
    (content: string, options?: { parentMessageId?: string; attachments?: any[] }) => {
      emit('chat:message', {
        conversationId,
        content,
        ...options,
      });
    },
    [emit, conversationId]
  );

  // Typing indicator
  const startTyping = useCallback(() => {
    emit('chat:typing', { conversationId });
  }, [emit, conversationId]);

  const stopTyping = useCallback(() => {
    emit('chat:stop_typing', { conversationId });
  }, [emit, conversationId]);

  return {
    isConnected,
    sendMessage,
    startTyping,
    stopTyping,
  };
}
```

### 9.3 Job Socket Hook

```typescript
// src/hooks/useJobSocket.ts

import { useEffect, useCallback } from 'react';
import { useSocket } from './useSocket';
import { useJobStore } from '../stores/job-store';
import type {
  JobProgressPayload,
  JobStepPayload,
  JobCompletedPayload,
  JobFailedPayload,
} from '../types/socket-events';

interface UseJobSocketOptions {
  jobId: string;
  onProgress?: (progress: JobProgressPayload) => void;
  onComplete?: (result: JobCompletedPayload) => void;
  onError?: (error: JobFailedPayload) => void;
}

export function useJobSocket(options: UseJobSocketOptions) {
  const { jobId, onProgress, onComplete, onError } = options;
  const { socket, isConnected, emit, on, off } = useSocket();
  const {
    updateJobProgress,
    updateJobStep,
    setJobComplete,
    setJobFailed,
  } = useJobStore();

  // Subscribe to job
  useEffect(() => {
    if (isConnected && jobId) {
      emit('job:subscribe', { jobId });

      return () => {
        emit('job:unsubscribe', { jobId });
      };
    }
  }, [isConnected, jobId, emit]);

  // Handle job events
  useEffect(() => {
    const handleProgress = (data: JobProgressPayload) => {
      updateJobProgress(data.jobId, data.progress, data.currentStep);
      onProgress?.(data);
    };

    const handleStepStarted = (data: JobStepPayload) => {
      updateJobStep(data.jobId, data.stepNumber, 'started');
    };

    const handleStepCompleted = (data: JobStepPayload) => {
      updateJobStep(data.jobId, data.stepNumber, 'completed', data.output);
    };

    const handleComplete = (data: JobCompletedPayload) => {
      setJobComplete(data.jobId, data.result);
      onComplete?.(data);
    };

    const handleFailed = (data: JobFailedPayload) => {
      setJobFailed(data.jobId, data.error);
      onError?.(data);
    };

    const handleCancelled = (data: { jobId: string }) => {
      setJobFailed(data.jobId, 'Job cancelled');
    };

    on('job:progress', handleProgress);
    on('job:step_started', handleStepStarted);
    on('job:step_completed', handleStepCompleted);
    on('job:completed', handleComplete);
    on('job:failed', handleFailed);
    on('job:cancelled', handleCancelled);

    return () => {
      off('job:progress');
      off('job:step_started');
      off('job:step_completed');
      off('job:completed');
      off('job:failed');
      off('job:cancelled');
    };
  }, [on, off, updateJobProgress, updateJobStep, setJobComplete, setJobFailed, onProgress, onComplete, onError]);

  // Cancel job
  const cancelJob = useCallback(() => {
    emit('job:cancel', { jobId });
  }, [emit, jobId]);

  return {
    isConnected,
    cancelJob,
  };
}
```

---

## Summary

This Real-time & WebSocket Architecture document covers:

1. **Socket.io Server**: Complete server setup with authentication and event handling
2. **Room Management**: Dynamic room joining/leaving with authorization
3. **Event System**: Comprehensive event types for all real-time features
4. **Message Streaming**: Real-time AI response streaming with chunked delivery
5. **Presence System**: User online/offline status tracking
6. **Notifications**: Real-time notification delivery
7. **Scaling**: Redis adapter, Nginx configuration, and PM2 clustering
8. **Client Integration**: React hooks for socket connections

**Next Part:** Security, Auth & DevOps Architecture (Part 7)

---

*Document Version: 1.0 | Last Updated: January 2026*
