# MULTINOTES AI - TECHNICAL ARCHITECTURE DOCUMENT

## PART 2: FRONTEND ARCHITECTURE

**Document Version:** 1.0
**Date:** January 20, 2025
**Classification:** Technical Specification

---

## TABLE OF CONTENTS - PART 2

1. [Frontend Overview](#1-frontend-overview)
2. [Project Structure](#2-project-structure)
3. [Component Architecture](#3-component-architecture)
4. [State Management](#4-state-management)
5. [Routing Architecture](#5-routing-architecture)
6. [UI/UX Design System](#6-uiux-design-system)
7. [Real-time Communication](#7-real-time-communication)
8. [Performance Optimization](#8-performance-optimization)

---

## 1. FRONTEND OVERVIEW

### 1.1 Technology Stack

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        FRONTEND TECHNOLOGY STACK                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CORE FRAMEWORK                                                              │
│  ──────────────                                                              │
│  • Next.js 14.x (App Router)     - React framework with SSR/SSG            │
│  • React 18.x                     - UI library with concurrent features     │
│  • TypeScript 5.x                 - Type safety and better DX               │
│                                                                              │
│  STYLING                                                                     │
│  ───────                                                                     │
│  • Tailwind CSS 3.4               - Utility-first CSS framework             │
│  • shadcn/ui                      - Accessible component primitives         │
│  • Radix UI                       - Headless UI components                  │
│  • Framer Motion                  - Animation library                       │
│  • Lucide React                   - Icon library                            │
│                                                                              │
│  STATE MANAGEMENT                                                            │
│  ────────────────                                                            │
│  • Zustand                        - Lightweight global state                │
│  • TanStack Query (React Query)   - Server state & caching                  │
│  • React Hook Form                - Form state management                   │
│  • Zod                            - Schema validation                       │
│                                                                              │
│  DATA FETCHING                                                               │
│  ─────────────                                                               │
│  • Axios                          - HTTP client                             │
│  • TanStack Query                 - Data fetching & caching                 │
│  • Socket.io Client               - WebSocket communication                 │
│                                                                              │
│  UTILITIES                                                                   │
│  ─────────                                                                   │
│  • date-fns                       - Date manipulation                       │
│  • lodash-es                      - Utility functions                       │
│  • uuid                           - Unique ID generation                    │
│  • clsx / tailwind-merge          - Conditional classes                     │
│                                                                              │
│  DEVELOPMENT                                                                 │
│  ───────────                                                                 │
│  • ESLint                         - Code linting                            │
│  • Prettier                       - Code formatting                         │
│  • Husky                          - Git hooks                               │
│  • lint-staged                    - Staged file linting                     │
│  • Jest + Testing Library         - Unit testing                            │
│  • Playwright                     - E2E testing                             │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         FRONTEND ARCHITECTURE                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                           PRESENTATION LAYER                          │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │  │
│  │  │    Pages    │  │   Layouts   │  │  Components │  │    Views    │  │  │
│  │  │  (Routes)   │  │  (Wrappers) │  │    (UI)     │  │  (Features) │  │  │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  │  │
│  │         │                │                │                │         │  │
│  │         └────────────────┴────────────────┴────────────────┘         │  │
│  └───────────────────────────────────┬───────────────────────────────────┘  │
│                                      │                                       │
│  ┌───────────────────────────────────┴───────────────────────────────────┐  │
│  │                           APPLICATION LAYER                           │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │  │
│  │  │   Hooks     │  │   Context   │  │  Providers  │  │   Utils     │  │  │
│  │  │  (Custom)   │  │  (React)    │  │  (Wrappers) │  │  (Helpers)  │  │  │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  │  │
│  │         │                │                │                │         │  │
│  │         └────────────────┴────────────────┴────────────────┘         │  │
│  └───────────────────────────────────┬───────────────────────────────────┘  │
│                                      │                                       │
│  ┌───────────────────────────────────┴───────────────────────────────────┐  │
│  │                             STATE LAYER                               │  │
│  │  ┌─────────────────────────────┐  ┌─────────────────────────────┐    │  │
│  │  │         ZUSTAND             │  │      TANSTACK QUERY         │    │  │
│  │  │   ┌───────────────────┐     │  │   ┌───────────────────┐     │    │  │
│  │  │   │    Auth Store     │     │  │   │   Chat Queries    │     │    │  │
│  │  │   │    Chat Store     │     │  │   │  Solution Queries │     │    │  │
│  │  │   │    UI Store       │     │  │   │   User Queries    │     │    │  │
│  │  │   │   Agent Store     │     │  │   │  Library Queries  │     │    │  │
│  │  │   └───────────────────┘     │  │   └───────────────────┘     │    │  │
│  │  └─────────────────────────────┘  └─────────────────────────────┘    │  │
│  └───────────────────────────────────┬───────────────────────────────────┘  │
│                                      │                                       │
│  ┌───────────────────────────────────┴───────────────────────────────────┐  │
│  │                            SERVICE LAYER                              │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │  │
│  │  │  API Client │  │  WebSocket  │  │  Storage    │  │   Auth      │  │  │
│  │  │   (Axios)   │  │ (Socket.io) │  │ (Local/S3)  │  │  Service    │  │  │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  │  │
│  │         │                │                │                │         │  │
│  │         └────────────────┴────────────────┴────────────────┘         │  │
│  └───────────────────────────────────┬───────────────────────────────────┘  │
│                                      │                                       │
│                                      ▼                                       │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                           BACKEND APIs                                │  │
│  │              REST API (4000) │ WebSocket (4001) │ AI Services         │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. PROJECT STRUCTURE

### 2.1 Directory Structure

```
frontend/
├── .next/                          # Next.js build output
├── node_modules/                   # Dependencies
├── public/                         # Static assets
│   ├── fonts/                      # Custom fonts
│   ├── images/                     # Static images
│   │   ├── logo/
│   │   ├── icons/
│   │   └── illustrations/
│   ├── locales/                    # i18n translations
│   └── favicon.ico
│
├── src/
│   ├── app/                        # Next.js App Router
│   │   ├── (auth)/                 # Auth route group
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   ├── register/
│   │   │   │   └── page.tsx
│   │   │   ├── forgot-password/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx
│   │   │
│   │   ├── (dashboard)/            # Main app route group
│   │   │   ├── chat/               # Chat module
│   │   │   │   ├── page.tsx        # Solo chat
│   │   │   │   ├── multi-llm/
│   │   │   │   │   └── page.tsx    # Multi-LLM comparison
│   │   │   │   ├── group/
│   │   │   │   │   ├── page.tsx    # Group chat list
│   │   │   │   │   └── [id]/
│   │   │   │   │       └── page.tsx # Individual group chat
│   │   │   │   └── layout.tsx
│   │   │   │
│   │   │   ├── solutions/          # Agentic AI Solutions
│   │   │   │   ├── page.tsx        # Solutions library
│   │   │   │   ├── [slug]/
│   │   │   │   │   ├── page.tsx    # Solution detail
│   │   │   │   │   └── execute/
│   │   │   │   │       └── page.tsx # Execution page
│   │   │   │   └── layout.tsx
│   │   │   │
│   │   │   ├── library/            # My Library
│   │   │   │   ├── page.tsx        # Library overview
│   │   │   │   ├── conversations/
│   │   │   │   │   └── page.tsx
│   │   │   │   ├── outputs/
│   │   │   │   │   └── page.tsx
│   │   │   │   └── layout.tsx
│   │   │   │
│   │   │   ├── prompt-engineer/    # Prompt Engineer
│   │   │   │   ├── page.tsx        # Learning mode
│   │   │   │   └── layout.tsx
│   │   │   │
│   │   │   ├── settings/           # User settings
│   │   │   │   ├── page.tsx
│   │   │   │   ├── profile/
│   │   │   │   │   └── page.tsx
│   │   │   │   ├── billing/
│   │   │   │   │   └── page.tsx
│   │   │   │   ├── wallet/
│   │   │   │   │   └── page.tsx
│   │   │   │   └── layout.tsx
│   │   │   │
│   │   │   └── layout.tsx          # Dashboard layout
│   │   │
│   │   ├── api/                    # API routes (BFF)
│   │   │   ├── auth/
│   │   │   │   └── [...nextauth]/
│   │   │   │       └── route.ts
│   │   │   ├── upload/
│   │   │   │   └── route.ts
│   │   │   └── health/
│   │   │       └── route.ts
│   │   │
│   │   ├── layout.tsx              # Root layout
│   │   ├── page.tsx                # Landing page (redirects to chat)
│   │   ├── loading.tsx             # Global loading
│   │   ├── error.tsx               # Global error
│   │   ├── not-found.tsx           # 404 page
│   │   └── globals.css             # Global styles
│   │
│   ├── components/                 # React components
│   │   ├── ui/                     # Base UI components (shadcn)
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── dropdown-menu.tsx
│   │   │   ├── select.tsx
│   │   │   ├── textarea.tsx
│   │   │   ├── avatar.tsx
│   │   │   ├── badge.tsx
│   │   │   ├── card.tsx
│   │   │   ├── tabs.tsx
│   │   │   ├── toast.tsx
│   │   │   ├── tooltip.tsx
│   │   │   ├── skeleton.tsx
│   │   │   ├── progress.tsx
│   │   │   ├── slider.tsx
│   │   │   ├── switch.tsx
│   │   │   ├── checkbox.tsx
│   │   │   ├── radio-group.tsx
│   │   │   ├── separator.tsx
│   │   │   ├── scroll-area.tsx
│   │   │   ├── sheet.tsx
│   │   │   ├── popover.tsx
│   │   │   ├── command.tsx
│   │   │   └── index.ts
│   │   │
│   │   ├── layout/                 # Layout components
│   │   │   ├── header.tsx
│   │   │   ├── sidebar.tsx
│   │   │   ├── footer.tsx
│   │   │   ├── mobile-nav.tsx
│   │   │   ├── breadcrumbs.tsx
│   │   │   └── index.ts
│   │   │
│   │   ├── chat/                   # Chat components
│   │   │   ├── chat-container.tsx
│   │   │   ├── chat-input.tsx
│   │   │   ├── chat-message.tsx
│   │   │   ├── chat-message-list.tsx
│   │   │   ├── chat-sidebar.tsx
│   │   │   ├── chat-header.tsx
│   │   │   ├── llm-selector.tsx
│   │   │   ├── file-upload.tsx
│   │   │   ├── voice-input.tsx
│   │   │   ├── message-actions.tsx
│   │   │   ├── typing-indicator.tsx
│   │   │   ├── multi-llm/
│   │   │   │   ├── comparison-view.tsx
│   │   │   │   ├── response-card.tsx
│   │   │   │   └── llm-picker.tsx
│   │   │   ├── group-chat/
│   │   │   │   ├── group-container.tsx
│   │   │   │   ├── participant-list.tsx
│   │   │   │   ├── agent-avatar.tsx
│   │   │   │   ├── moderator-message.tsx
│   │   │   │   ├── invite-modal.tsx
│   │   │   │   └── agent-picker.tsx
│   │   │   └── index.ts
│   │   │
│   │   ├── solutions/              # Solution components
│   │   │   ├── solution-card.tsx
│   │   │   ├── solution-grid.tsx
│   │   │   ├── solution-detail.tsx
│   │   │   ├── solution-form.tsx
│   │   │   ├── execution-progress.tsx
│   │   │   ├── agent-progress.tsx
│   │   │   ├── output-viewer.tsx
│   │   │   ├── category-filter.tsx
│   │   │   ├── price-display.tsx
│   │   │   ├── review-list.tsx
│   │   │   └── index.ts
│   │   │
│   │   ├── library/                # Library components
│   │   │   ├── library-grid.tsx
│   │   │   ├── library-item.tsx
│   │   │   ├── conversation-list.tsx
│   │   │   ├── output-list.tsx
│   │   │   ├── version-history.tsx
│   │   │   ├── share-dialog.tsx
│   │   │   └── index.ts
│   │   │
│   │   ├── prompt-engineer/        # Prompt Engineer components
│   │   │   ├── technique-selector.tsx
│   │   │   ├── prompt-preview.tsx
│   │   │   ├── technique-card.tsx
│   │   │   ├── learning-module.tsx
│   │   │   ├── playground.tsx
│   │   │   └── index.ts
│   │   │
│   │   ├── auth/                   # Auth components
│   │   │   ├── login-form.tsx
│   │   │   ├── register-form.tsx
│   │   │   ├── forgot-password-form.tsx
│   │   │   ├── oauth-buttons.tsx
│   │   │   └── index.ts
│   │   │
│   │   ├── billing/                # Billing components
│   │   │   ├── wallet-card.tsx
│   │   │   ├── recharge-modal.tsx
│   │   │   ├── transaction-history.tsx
│   │   │   ├── subscription-card.tsx
│   │   │   ├── payment-form.tsx
│   │   │   └── index.ts
│   │   │
│   │   └── shared/                 # Shared components
│   │       ├── loading-spinner.tsx
│   │       ├── error-boundary.tsx
│   │       ├── empty-state.tsx
│   │       ├── confirmation-dialog.tsx
│   │       ├── search-input.tsx
│   │       ├── pagination.tsx
│   │       ├── file-preview.tsx
│   │       ├── markdown-renderer.tsx
│   │       ├── code-block.tsx
│   │       ├── copy-button.tsx
│   │       └── index.ts
│   │
│   ├── hooks/                      # Custom hooks
│   │   ├── use-auth.ts
│   │   ├── use-chat.ts
│   │   ├── use-socket.ts
│   │   ├── use-solutions.ts
│   │   ├── use-library.ts
│   │   ├── use-wallet.ts
│   │   ├── use-upload.ts
│   │   ├── use-media-query.ts
│   │   ├── use-local-storage.ts
│   │   ├── use-debounce.ts
│   │   ├── use-intersection.ts
│   │   ├── use-clipboard.ts
│   │   └── index.ts
│   │
│   ├── stores/                     # Zustand stores
│   │   ├── auth-store.ts
│   │   ├── chat-store.ts
│   │   ├── ui-store.ts
│   │   ├── agent-store.ts
│   │   ├── solution-store.ts
│   │   └── index.ts
│   │
│   ├── services/                   # API services
│   │   ├── api/
│   │   │   ├── client.ts           # Axios instance
│   │   │   ├── auth.ts
│   │   │   ├── chat.ts
│   │   │   ├── solutions.ts
│   │   │   ├── library.ts
│   │   │   ├── users.ts
│   │   │   ├── billing.ts
│   │   │   ├── upload.ts
│   │   │   └── index.ts
│   │   │
│   │   ├── socket/
│   │   │   ├── client.ts           # Socket.io instance
│   │   │   ├── events.ts           # Event handlers
│   │   │   └── index.ts
│   │   │
│   │   └── storage/
│   │       ├── local.ts
│   │       └── index.ts
│   │
│   ├── lib/                        # Utility libraries
│   │   ├── utils.ts                # General utilities
│   │   ├── cn.ts                   # Class name merger
│   │   ├── format.ts               # Formatters
│   │   ├── validation.ts           # Zod schemas
│   │   ├── constants.ts            # App constants
│   │   └── index.ts
│   │
│   ├── types/                      # TypeScript types
│   │   ├── api.ts                  # API response types
│   │   ├── chat.ts                 # Chat types
│   │   ├── solution.ts             # Solution types
│   │   ├── user.ts                 # User types
│   │   ├── agent.ts                # Agent types
│   │   ├── billing.ts              # Billing types
│   │   └── index.ts
│   │
│   ├── config/                     # Configuration
│   │   ├── site.ts                 # Site metadata
│   │   ├── navigation.ts           # Nav items
│   │   ├── solutions.ts            # Solution configs
│   │   ├── agents.ts               # Agent personas
│   │   └── index.ts
│   │
│   └── providers/                  # React providers
│       ├── query-provider.tsx      # TanStack Query
│       ├── socket-provider.tsx     # Socket.io
│       ├── theme-provider.tsx      # Theme
│       ├── toast-provider.tsx      # Notifications
│       └── index.tsx
│
├── .env.local                      # Local environment
├── .env.production                 # Production environment
├── .eslintrc.json                  # ESLint config
├── .prettierrc                     # Prettier config
├── next.config.js                  # Next.js config
├── tailwind.config.ts              # Tailwind config
├── tsconfig.json                   # TypeScript config
├── postcss.config.js               # PostCSS config
├── package.json
├── Dockerfile
└── README.md
```

---

## 3. COMPONENT ARCHITECTURE

### 3.1 Component Hierarchy

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        COMPONENT HIERARCHY                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ROOT LAYOUT (src/app/layout.tsx)                                           │
│  ├── Providers                                                               │
│  │   ├── QueryProvider (TanStack Query)                                     │
│  │   ├── ThemeProvider (dark/light mode)                                    │
│  │   ├── SocketProvider (WebSocket connection)                              │
│  │   └── ToastProvider (notifications)                                      │
│  │                                                                           │
│  └── DASHBOARD LAYOUT (src/app/(dashboard)/layout.tsx)                      │
│      ├── Header                                                              │
│      │   ├── Logo                                                           │
│      │   ├── NavigationMenu                                                 │
│      │   ├── SearchCommand                                                  │
│      │   ├── WalletBalance                                                  │
│      │   ├── NotificationBell                                               │
│      │   └── UserMenu                                                       │
│      │                                                                       │
│      ├── Sidebar                                                             │
│      │   ├── ChatModeSelector                                               │
│      │   │   ├── SoloChatButton                                            │
│      │   │   ├── MultiLLMButton                                            │
│      │   │   └── GroupChatButton                                           │
│      │   ├── ConversationList                                               │
│      │   ├── SolutionsQuickAccess                                          │
│      │   ├── LibraryQuickAccess                                            │
│      │   └── PromptEngineerButton                                          │
│      │                                                                       │
│      └── MainContent                                                         │
│          ├── PAGE: Chat                                                     │
│          │   ├── ChatHeader                                                │
│          │   │   ├── ConversationTitle                                     │
│          │   │   ├── LLMSelector                                           │
│          │   │   └── ChatActions                                           │
│          │   ├── ChatMessageList                                           │
│          │   │   └── ChatMessage (multiple)                                │
│          │   │       ├── MessageAvatar                                     │
│          │   │       ├── MessageContent                                    │
│          │   │       │   ├── MarkdownRenderer                              │
│          │   │       │   ├── CodeBlock                                     │
│          │   │       │   └── FilePreview                                   │
│          │   │       └── MessageActions                                    │
│          │   └── ChatInput                                                  │
│          │       ├── FileUpload                                            │
│          │       ├── VoiceInput                                            │
│          │       ├── TextArea                                              │
│          │       ├── PromptEngineerTrigger                                 │
│          │       └── SendButton                                            │
│          │                                                                  │
│          ├── PAGE: Solutions                                                │
│          │   ├── SolutionHeader                                            │
│          │   │   ├── CategoryFilter                                        │
│          │   │   ├── SearchInput                                           │
│          │   │   └── SortSelector                                          │
│          │   └── SolutionGrid                                              │
│          │       └── SolutionCard (multiple)                               │
│          │           ├── SolutionThumbnail                                 │
│          │           ├── SolutionTitle                                     │
│          │           ├── AgentCount                                        │
│          │           ├── Rating                                            │
│          │           └── PriceDisplay                                      │
│          │                                                                  │
│          ├── PAGE: Solution Execution                                       │
│          │   ├── SolutionForm                                              │
│          │   │   └── FormField (multiple, dynamic)                         │
│          │   ├── ExecutionProgress                                         │
│          │   │   └── AgentProgress (multiple)                              │
│          │   └── OutputViewer                                              │
│          │       ├── PDFViewer                                             │
│          │       ├── DownloadButton                                        │
│          │       └── ShareButton                                           │
│          │                                                                  │
│          └── PAGE: Group Chat                                              │
│              ├── GroupChatHeader                                           │
│              │   ├── GroupTitle                                            │
│              │   ├── ParticipantAvatars                                    │
│              │   └── GroupSettings                                         │
│              ├── ParticipantPanel                                          │
│              │   ├── HumanParticipant (multiple)                           │
│              │   ├── AIAgent (multiple)                                    │
│              │   └── AddParticipantButton                                  │
│              ├── GroupMessageList                                          │
│              │   └── GroupMessage (multiple)                               │
│              │       ├── ParticipantAvatar                                 │
│              │       ├── ParticipantName                                   │
│              │       └── MessageContent                                    │
│              └── GroupChatInput                                            │
│                  └── MentionInput                                          │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Core Component Implementations

#### 3.2.1 Chat Container Component

```typescript
// src/components/chat/chat-container.tsx
'use client';

import { useEffect, useRef, useCallback } from 'react';
import { useChat } from '@/hooks/use-chat';
import { useSocket } from '@/hooks/use-socket';
import { useChatStore } from '@/stores/chat-store';
import { ChatHeader } from './chat-header';
import { ChatMessageList } from './chat-message-list';
import { ChatInput } from './chat-input';
import { TypingIndicator } from './typing-indicator';
import { cn } from '@/lib/utils';

interface ChatContainerProps {
  conversationId?: string;
  mode: 'solo' | 'multi-llm' | 'group';
  className?: string;
}

export function ChatContainer({
  conversationId,
  mode,
  className
}: ChatContainerProps) {
  const messagesEndRef = useRef<HTMLDivElement>(null);
  const { socket, isConnected } = useSocket();

  const {
    messages,
    isLoading,
    isStreaming,
    selectedLLM,
    sendMessage,
    regenerateMessage,
    editMessage,
  } = useChat(conversationId);

  const { currentConversation, setCurrentConversation } = useChatStore();

  // Auto-scroll to bottom on new messages
  const scrollToBottom = useCallback(() => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, []);

  useEffect(() => {
    scrollToBottom();
  }, [messages, scrollToBottom]);

  // Socket event listeners
  useEffect(() => {
    if (!socket || !conversationId) return;

    socket.emit('join:conversation', { conversationId });

    socket.on('message:new', (message) => {
      // Handle new message from other participants
    });

    socket.on('message:stream', (chunk) => {
      // Handle streaming response
    });

    socket.on('typing:start', (data) => {
      // Show typing indicator
    });

    socket.on('typing:stop', (data) => {
      // Hide typing indicator
    });

    return () => {
      socket.emit('leave:conversation', { conversationId });
      socket.off('message:new');
      socket.off('message:stream');
      socket.off('typing:start');
      socket.off('typing:stop');
    };
  }, [socket, conversationId]);

  const handleSendMessage = async (content: string, files?: File[]) => {
    await sendMessage({
      content,
      files,
      llm: selectedLLM,
      conversationId,
    });
  };

  return (
    <div className={cn(
      'flex flex-col h-full',
      className
    )}>
      {/* Header */}
      <ChatHeader
        conversation={currentConversation}
        mode={mode}
        isConnected={isConnected}
      />

      {/* Messages */}
      <div className="flex-1 overflow-y-auto px-4 py-6">
        <ChatMessageList
          messages={messages}
          isLoading={isLoading}
          onRegenerate={regenerateMessage}
          onEdit={editMessage}
        />

        {isStreaming && <TypingIndicator />}

        <div ref={messagesEndRef} />
      </div>

      {/* Input */}
      <div className="border-t bg-background p-4">
        <ChatInput
          onSend={handleSendMessage}
          isLoading={isLoading || isStreaming}
          mode={mode}
        />
      </div>
    </div>
  );
}
```

#### 3.2.2 Chat Message Component

```typescript
// src/components/chat/chat-message.tsx
'use client';

import { useState } from 'react';
import { format } from 'date-fns';
import {
  Copy,
  RefreshCw,
  Edit2,
  ThumbsUp,
  ThumbsDown,
  MoreHorizontal
} from 'lucide-react';
import { Avatar, AvatarFallback, AvatarImage } from '@/components/ui/avatar';
import { Button } from '@/components/ui/button';
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu';
import { MarkdownRenderer } from '@/components/shared/markdown-renderer';
import { FilePreview } from '@/components/shared/file-preview';
import { useClipboard } from '@/hooks/use-clipboard';
import { cn } from '@/lib/utils';
import type { Message } from '@/types/chat';

interface ChatMessageProps {
  message: Message;
  isLast?: boolean;
  onRegenerate?: (messageId: string) => void;
  onEdit?: (messageId: string, content: string) => void;
  onFeedback?: (messageId: string, type: 'positive' | 'negative') => void;
}

export function ChatMessage({
  message,
  isLast,
  onRegenerate,
  onEdit,
  onFeedback,
}: ChatMessageProps) {
  const [isEditing, setIsEditing] = useState(false);
  const [editContent, setEditContent] = useState(message.content);
  const { copy, copied } = useClipboard();

  const isUser = message.role === 'user';
  const isAssistant = message.role === 'assistant';

  const handleCopy = () => {
    copy(message.content);
  };

  const handleRegenerate = () => {
    onRegenerate?.(message.id);
  };

  const handleEdit = () => {
    if (isEditing && editContent !== message.content) {
      onEdit?.(message.id, editContent);
    }
    setIsEditing(!isEditing);
  };

  return (
    <div
      className={cn(
        'group flex gap-4 py-4',
        isUser ? 'flex-row-reverse' : 'flex-row'
      )}
    >
      {/* Avatar */}
      <Avatar className="h-8 w-8 shrink-0">
        {isUser ? (
          <>
            <AvatarImage src={message.user?.avatar} />
            <AvatarFallback>
              {message.user?.name?.charAt(0) || 'U'}
            </AvatarFallback>
          </>
        ) : (
          <>
            <AvatarImage src={`/images/llm/${message.llm}.png`} />
            <AvatarFallback>AI</AvatarFallback>
          </>
        )}
      </Avatar>

      {/* Content */}
      <div
        className={cn(
          'flex flex-col max-w-[80%] space-y-2',
          isUser ? 'items-end' : 'items-start'
        )}
      >
        {/* Header */}
        <div className="flex items-center gap-2 text-sm text-muted-foreground">
          <span className="font-medium">
            {isUser ? 'You' : message.llm || 'Assistant'}
          </span>
          <span>•</span>
          <span>{format(new Date(message.createdAt), 'h:mm a')}</span>
        </div>

        {/* Message Body */}
        <div
          className={cn(
            'rounded-2xl px-4 py-3',
            isUser
              ? 'bg-primary text-primary-foreground'
              : 'bg-muted'
          )}
        >
          {isEditing ? (
            <textarea
              value={editContent}
              onChange={(e) => setEditContent(e.target.value)}
              className="w-full min-h-[100px] bg-transparent resize-none focus:outline-none"
            />
          ) : (
            <MarkdownRenderer content={message.content} />
          )}

          {/* File Attachments */}
          {message.files && message.files.length > 0 && (
            <div className="mt-3 flex flex-wrap gap-2">
              {message.files.map((file) => (
                <FilePreview key={file.id} file={file} />
              ))}
            </div>
          )}
        </div>

        {/* Actions */}
        <div
          className={cn(
            'flex items-center gap-1 opacity-0 group-hover:opacity-100 transition-opacity',
            isUser ? 'flex-row-reverse' : 'flex-row'
          )}
        >
          <Button
            variant="ghost"
            size="icon"
            className="h-8 w-8"
            onClick={handleCopy}
          >
            <Copy className="h-4 w-4" />
          </Button>

          {isAssistant && (
            <>
              <Button
                variant="ghost"
                size="icon"
                className="h-8 w-8"
                onClick={handleRegenerate}
              >
                <RefreshCw className="h-4 w-4" />
              </Button>

              <Button
                variant="ghost"
                size="icon"
                className="h-8 w-8"
                onClick={() => onFeedback?.(message.id, 'positive')}
              >
                <ThumbsUp className="h-4 w-4" />
              </Button>

              <Button
                variant="ghost"
                size="icon"
                className="h-8 w-8"
                onClick={() => onFeedback?.(message.id, 'negative')}
              >
                <ThumbsDown className="h-4 w-4" />
              </Button>
            </>
          )}

          {isUser && (
            <Button
              variant="ghost"
              size="icon"
              className="h-8 w-8"
              onClick={handleEdit}
            >
              <Edit2 className="h-4 w-4" />
            </Button>
          )}

          <DropdownMenu>
            <DropdownMenuTrigger asChild>
              <Button variant="ghost" size="icon" className="h-8 w-8">
                <MoreHorizontal className="h-4 w-4" />
              </Button>
            </DropdownMenuTrigger>
            <DropdownMenuContent align={isUser ? 'end' : 'start'}>
              <DropdownMenuItem onClick={handleCopy}>
                Copy to clipboard
              </DropdownMenuItem>
              <DropdownMenuItem>Share message</DropdownMenuItem>
              <DropdownMenuItem>View raw</DropdownMenuItem>
            </DropdownMenuContent>
          </DropdownMenu>
        </div>
      </div>
    </div>
  );
}
```

#### 3.2.3 Solution Card Component

```typescript
// src/components/solutions/solution-card.tsx
'use client';

import { Star, Bot, Clock, Sparkles } from 'lucide-react';
import { Card, CardContent, CardFooter } from '@/components/ui/card';
import { Badge } from '@/components/ui/badge';
import { Button } from '@/components/ui/button';
import { cn } from '@/lib/utils';
import type { Solution } from '@/types/solution';

interface SolutionCardProps {
  solution: Solution;
  onClick?: () => void;
  className?: string;
}

export function SolutionCard({
  solution,
  onClick,
  className
}: SolutionCardProps) {
  return (
    <Card
      className={cn(
        'cursor-pointer transition-all hover:shadow-lg hover:scale-[1.02]',
        className
      )}
      onClick={onClick}
    >
      {/* Thumbnail */}
      <div className="relative h-40 bg-gradient-to-br from-primary/10 to-primary/5 rounded-t-lg">
        <div className="absolute inset-0 flex items-center justify-center">
          <span className="text-5xl">{solution.icon}</span>
        </div>

        {solution.featured && (
          <Badge
            className="absolute top-3 left-3"
            variant="secondary"
          >
            <Sparkles className="h-3 w-3 mr-1" />
            Featured
          </Badge>
        )}

        <Badge
          className="absolute top-3 right-3"
          variant="outline"
        >
          {solution.category}
        </Badge>
      </div>

      <CardContent className="pt-4">
        {/* Title */}
        <h3 className="font-semibold text-lg line-clamp-1">
          {solution.name}
        </h3>

        {/* Description */}
        <p className="text-sm text-muted-foreground mt-1 line-clamp-2">
          {solution.description}
        </p>

        {/* Stats */}
        <div className="flex items-center gap-4 mt-4 text-sm text-muted-foreground">
          <div className="flex items-center gap-1">
            <Bot className="h-4 w-4" />
            <span>{solution.agentCount} agents</span>
          </div>

          <div className="flex items-center gap-1">
            <Clock className="h-4 w-4" />
            <span>{solution.estimatedTime}</span>
          </div>

          <div className="flex items-center gap-1">
            <Star className="h-4 w-4 fill-yellow-400 text-yellow-400" />
            <span>{solution.rating.toFixed(1)}</span>
          </div>
        </div>
      </CardContent>

      <CardFooter className="flex items-center justify-between pt-0">
        {/* Price */}
        <div className="text-lg font-bold text-primary">
          ${solution.price.toFixed(2)}
        </div>

        {/* Usage count */}
        <span className="text-sm text-muted-foreground">
          {solution.usageCount.toLocaleString()} uses
        </span>
      </CardFooter>
    </Card>
  );
}
```

---

## 4. STATE MANAGEMENT

### 4.1 Zustand Stores

```typescript
// src/stores/auth-store.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';
import type { User } from '@/types/user';

interface AuthState {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  isLoading: boolean;

  // Actions
  setUser: (user: User | null) => void;
  setToken: (token: string | null) => void;
  login: (user: User, token: string) => void;
  logout: () => void;
  updateUser: (updates: Partial<User>) => void;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set, get) => ({
      user: null,
      token: null,
      isAuthenticated: false,
      isLoading: true,

      setUser: (user) => set({
        user,
        isAuthenticated: !!user,
        isLoading: false
      }),

      setToken: (token) => set({ token }),

      login: (user, token) => set({
        user,
        token,
        isAuthenticated: true,
        isLoading: false,
      }),

      logout: () => set({
        user: null,
        token: null,
        isAuthenticated: false,
        isLoading: false,
      }),

      updateUser: (updates) => set((state) => ({
        user: state.user ? { ...state.user, ...updates } : null,
      })),
    }),
    {
      name: 'auth-storage',
      partialize: (state) => ({
        token: state.token,
        user: state.user,
      }),
    }
  )
);
```

```typescript
// src/stores/chat-store.ts
import { create } from 'zustand';
import type { Conversation, Message, LLMProvider } from '@/types/chat';

interface ChatState {
  // Conversations
  conversations: Conversation[];
  currentConversation: Conversation | null;

  // Messages
  messages: Map<string, Message[]>;
  streamingMessage: string | null;

  // UI State
  selectedLLM: LLMProvider;
  isLoading: boolean;
  isStreaming: boolean;

  // Actions
  setConversations: (conversations: Conversation[]) => void;
  setCurrentConversation: (conversation: Conversation | null) => void;
  addConversation: (conversation: Conversation) => void;
  updateConversation: (id: string, updates: Partial<Conversation>) => void;
  deleteConversation: (id: string) => void;

  setMessages: (conversationId: string, messages: Message[]) => void;
  addMessage: (conversationId: string, message: Message) => void;
  updateMessage: (conversationId: string, messageId: string, updates: Partial<Message>) => void;
  appendToStreamingMessage: (chunk: string) => void;
  finalizeStreamingMessage: () => void;

  setSelectedLLM: (llm: LLMProvider) => void;
  setIsLoading: (loading: boolean) => void;
  setIsStreaming: (streaming: boolean) => void;
}

export const useChatStore = create<ChatState>((set, get) => ({
  conversations: [],
  currentConversation: null,
  messages: new Map(),
  streamingMessage: null,
  selectedLLM: 'gpt-4-turbo',
  isLoading: false,
  isStreaming: false,

  setConversations: (conversations) => set({ conversations }),

  setCurrentConversation: (conversation) => set({ currentConversation: conversation }),

  addConversation: (conversation) => set((state) => ({
    conversations: [conversation, ...state.conversations],
  })),

  updateConversation: (id, updates) => set((state) => ({
    conversations: state.conversations.map((c) =>
      c.id === id ? { ...c, ...updates } : c
    ),
    currentConversation:
      state.currentConversation?.id === id
        ? { ...state.currentConversation, ...updates }
        : state.currentConversation,
  })),

  deleteConversation: (id) => set((state) => ({
    conversations: state.conversations.filter((c) => c.id !== id),
    currentConversation:
      state.currentConversation?.id === id ? null : state.currentConversation,
  })),

  setMessages: (conversationId, messages) => set((state) => {
    const newMessages = new Map(state.messages);
    newMessages.set(conversationId, messages);
    return { messages: newMessages };
  }),

  addMessage: (conversationId, message) => set((state) => {
    const newMessages = new Map(state.messages);
    const existing = newMessages.get(conversationId) || [];
    newMessages.set(conversationId, [...existing, message]);
    return { messages: newMessages };
  }),

  updateMessage: (conversationId, messageId, updates) => set((state) => {
    const newMessages = new Map(state.messages);
    const existing = newMessages.get(conversationId) || [];
    newMessages.set(
      conversationId,
      existing.map((m) => (m.id === messageId ? { ...m, ...updates } : m))
    );
    return { messages: newMessages };
  }),

  appendToStreamingMessage: (chunk) => set((state) => ({
    streamingMessage: (state.streamingMessage || '') + chunk,
  })),

  finalizeStreamingMessage: () => set({
    streamingMessage: null,
    isStreaming: false,
  }),

  setSelectedLLM: (llm) => set({ selectedLLM: llm }),
  setIsLoading: (loading) => set({ isLoading: loading }),
  setIsStreaming: (streaming) => set({ isStreaming: streaming }),
}));
```

### 4.2 TanStack Query Setup

```typescript
// src/services/api/chat.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { apiClient } from './client';
import type { Conversation, Message, SendMessageRequest } from '@/types/chat';

// Query Keys
export const chatKeys = {
  all: ['chat'] as const,
  conversations: () => [...chatKeys.all, 'conversations'] as const,
  conversation: (id: string) => [...chatKeys.conversations(), id] as const,
  messages: (conversationId: string) =>
    [...chatKeys.conversation(conversationId), 'messages'] as const,
};

// Fetch conversations
export function useConversations() {
  return useQuery({
    queryKey: chatKeys.conversations(),
    queryFn: async () => {
      const { data } = await apiClient.get<Conversation[]>('/chat/conversations');
      return data;
    },
    staleTime: 1000 * 60 * 5, // 5 minutes
  });
}

// Fetch single conversation
export function useConversation(id: string) {
  return useQuery({
    queryKey: chatKeys.conversation(id),
    queryFn: async () => {
      const { data } = await apiClient.get<Conversation>(`/chat/conversations/${id}`);
      return data;
    },
    enabled: !!id,
  });
}

// Fetch messages
export function useMessages(conversationId: string) {
  return useQuery({
    queryKey: chatKeys.messages(conversationId),
    queryFn: async () => {
      const { data } = await apiClient.get<Message[]>(
        `/chat/conversations/${conversationId}/messages`
      );
      return data;
    },
    enabled: !!conversationId,
  });
}

// Send message mutation
export function useSendMessage() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (request: SendMessageRequest) => {
      const { data } = await apiClient.post<Message>(
        `/chat/conversations/${request.conversationId}/messages`,
        request
      );
      return data;
    },
    onSuccess: (newMessage, variables) => {
      // Optimistically update messages
      queryClient.setQueryData(
        chatKeys.messages(variables.conversationId),
        (old: Message[] = []) => [...old, newMessage]
      );
    },
  });
}

// Create conversation mutation
export function useCreateConversation() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (title?: string) => {
      const { data } = await apiClient.post<Conversation>('/chat/conversations', {
        title,
      });
      return data;
    },
    onSuccess: (newConversation) => {
      queryClient.setQueryData(
        chatKeys.conversations(),
        (old: Conversation[] = []) => [newConversation, ...old]
      );
    },
  });
}
```

---

## 5. ROUTING ARCHITECTURE

### 5.1 Route Structure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ROUTE STRUCTURE                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  PUBLIC ROUTES (No Auth Required)                                            │
│  ────────────────────────────────────────────────────────────────────────── │
│  /                        → Landing page (redirect to /chat if logged in)   │
│  /login                   → Login page                                      │
│  /register                → Registration page                               │
│  /forgot-password         → Password recovery                               │
│  /reset-password          → Password reset                                  │
│  /verify-email            → Email verification                              │
│                                                                              │
│  PROTECTED ROUTES (Auth Required)                                            │
│  ────────────────────────────────────────────────────────────────────────── │
│  /chat                    → Solo chat (default landing)                     │
│  /chat/multi-llm          → Multi-LLM comparison mode                       │
│  /chat/group              → Group chat list                                 │
│  /chat/group/:id          → Specific group chat                             │
│  /chat/group/new          → Create new group chat                           │
│                                                                              │
│  /solutions               → Solutions library                               │
│  /solutions/:slug         → Solution detail page                            │
│  /solutions/:slug/execute → Solution execution                              │
│                                                                              │
│  /library                 → My Library overview                             │
│  /library/conversations   → All conversations                               │
│  /library/outputs         → All generated outputs                           │
│  /library/outputs/:id     → Specific output detail                          │
│                                                                              │
│  /prompt-engineer         → Prompt Engineer learning mode                   │
│  /prompt-engineer/learn   → Learning modules                                │
│  /prompt-engineer/practice→ Practice playground                             │
│                                                                              │
│  /settings                → Settings overview                               │
│  /settings/profile        → Profile settings                                │
│  /settings/billing        → Subscription & billing                          │
│  /settings/wallet         → Wallet management                               │
│  /settings/preferences    → App preferences                                 │
│  /settings/security       → Security settings                               │
│                                                                              │
│  API ROUTES (Backend for Frontend)                                           │
│  ────────────────────────────────────────────────────────────────────────── │
│  /api/auth/*              → NextAuth endpoints                              │
│  /api/upload              → File upload handler                             │
│  /api/health              → Health check                                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Route Middleware

```typescript
// src/middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

// Routes that don't require authentication
const publicRoutes = [
  '/',
  '/login',
  '/register',
  '/forgot-password',
  '/reset-password',
  '/verify-email',
];

// Routes that require authentication
const protectedRoutes = [
  '/chat',
  '/solutions',
  '/library',
  '/prompt-engineer',
  '/settings',
];

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  const token = request.cookies.get('auth-token')?.value;

  // Check if route is public
  const isPublicRoute = publicRoutes.some(
    (route) => pathname === route || pathname.startsWith(`${route}/`)
  );

  // Check if route is protected
  const isProtectedRoute = protectedRoutes.some(
    (route) => pathname === route || pathname.startsWith(`${route}/`)
  );

  // Redirect unauthenticated users from protected routes
  if (isProtectedRoute && !token) {
    const url = new URL('/login', request.url);
    url.searchParams.set('callbackUrl', pathname);
    return NextResponse.redirect(url);
  }

  // Redirect authenticated users from auth pages to chat
  if (isPublicRoute && token && pathname !== '/') {
    return NextResponse.redirect(new URL('/chat', request.url));
  }

  // Redirect root to chat for authenticated users
  if (pathname === '/' && token) {
    return NextResponse.redirect(new URL('/chat', request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: [
    /*
     * Match all request paths except:
     * - _next/static (static files)
     * - _next/image (image optimization files)
     * - favicon.ico (favicon file)
     * - public folder
     * - api routes
     */
    '/((?!_next/static|_next/image|favicon.ico|public|api).*)',
  ],
};
```

---

## 6. UI/UX DESIGN SYSTEM

### 6.1 Design Tokens

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss';

const config: Config = {
  darkMode: ['class'],
  content: [
    './src/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    container: {
      center: true,
      padding: '2rem',
      screens: {
        '2xl': '1400px',
      },
    },
    extend: {
      colors: {
        border: 'hsl(var(--border))',
        input: 'hsl(var(--input))',
        ring: 'hsl(var(--ring))',
        background: 'hsl(var(--background))',
        foreground: 'hsl(var(--foreground))',
        primary: {
          DEFAULT: 'hsl(var(--primary))',
          foreground: 'hsl(var(--primary-foreground))',
        },
        secondary: {
          DEFAULT: 'hsl(var(--secondary))',
          foreground: 'hsl(var(--secondary-foreground))',
        },
        destructive: {
          DEFAULT: 'hsl(var(--destructive))',
          foreground: 'hsl(var(--destructive-foreground))',
        },
        muted: {
          DEFAULT: 'hsl(var(--muted))',
          foreground: 'hsl(var(--muted-foreground))',
        },
        accent: {
          DEFAULT: 'hsl(var(--accent))',
          foreground: 'hsl(var(--accent-foreground))',
        },
        popover: {
          DEFAULT: 'hsl(var(--popover))',
          foreground: 'hsl(var(--popover-foreground))',
        },
        card: {
          DEFAULT: 'hsl(var(--card))',
          foreground: 'hsl(var(--card-foreground))',
        },
        // Custom brand colors
        brand: {
          50: '#f0f9ff',
          100: '#e0f2fe',
          200: '#bae6fd',
          300: '#7dd3fc',
          400: '#38bdf8',
          500: '#0ea5e9',
          600: '#0284c7',
          700: '#0369a1',
          800: '#075985',
          900: '#0c4a6e',
          950: '#082f49',
        },
        // LLM provider colors
        llm: {
          openai: '#10a37f',
          anthropic: '#cc785c',
          google: '#4285f4',
          meta: '#0668e1',
        },
      },
      borderRadius: {
        lg: 'var(--radius)',
        md: 'calc(var(--radius) - 2px)',
        sm: 'calc(var(--radius) - 4px)',
      },
      fontFamily: {
        sans: ['var(--font-inter)', 'system-ui', 'sans-serif'],
        mono: ['var(--font-jetbrains-mono)', 'monospace'],
      },
      fontSize: {
        'xs': ['0.75rem', { lineHeight: '1rem' }],
        'sm': ['0.875rem', { lineHeight: '1.25rem' }],
        'base': ['1rem', { lineHeight: '1.5rem' }],
        'lg': ['1.125rem', { lineHeight: '1.75rem' }],
        'xl': ['1.25rem', { lineHeight: '1.75rem' }],
        '2xl': ['1.5rem', { lineHeight: '2rem' }],
        '3xl': ['1.875rem', { lineHeight: '2.25rem' }],
        '4xl': ['2.25rem', { lineHeight: '2.5rem' }],
      },
      spacing: {
        '18': '4.5rem',
        '88': '22rem',
        '128': '32rem',
      },
      keyframes: {
        'accordion-down': {
          from: { height: '0' },
          to: { height: 'var(--radix-accordion-content-height)' },
        },
        'accordion-up': {
          from: { height: 'var(--radix-accordion-content-height)' },
          to: { height: '0' },
        },
        'fade-in': {
          from: { opacity: '0' },
          to: { opacity: '1' },
        },
        'slide-in-from-top': {
          from: { transform: 'translateY(-10px)', opacity: '0' },
          to: { transform: 'translateY(0)', opacity: '1' },
        },
        'slide-in-from-bottom': {
          from: { transform: 'translateY(10px)', opacity: '0' },
          to: { transform: 'translateY(0)', opacity: '1' },
        },
        'pulse-dot': {
          '0%, 100%': { transform: 'scale(1)', opacity: '1' },
          '50%': { transform: 'scale(1.5)', opacity: '0.5' },
        },
      },
      animation: {
        'accordion-down': 'accordion-down 0.2s ease-out',
        'accordion-up': 'accordion-up 0.2s ease-out',
        'fade-in': 'fade-in 0.3s ease-out',
        'slide-in-from-top': 'slide-in-from-top 0.3s ease-out',
        'slide-in-from-bottom': 'slide-in-from-bottom 0.3s ease-out',
        'pulse-dot': 'pulse-dot 1.5s ease-in-out infinite',
      },
    },
  },
  plugins: [
    require('tailwindcss-animate'),
    require('@tailwindcss/typography'),
  ],
};

export default config;
```

### 6.2 CSS Variables

```css
/* src/app/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;
    --card: 0 0% 100%;
    --card-foreground: 222.2 84% 4.9%;
    --popover: 0 0% 100%;
    --popover-foreground: 222.2 84% 4.9%;
    --primary: 199 89% 48%;
    --primary-foreground: 210 40% 98%;
    --secondary: 210 40% 96.1%;
    --secondary-foreground: 222.2 47.4% 11.2%;
    --muted: 210 40% 96.1%;
    --muted-foreground: 215.4 16.3% 46.9%;
    --accent: 210 40% 96.1%;
    --accent-foreground: 222.2 47.4% 11.2%;
    --destructive: 0 84.2% 60.2%;
    --destructive-foreground: 210 40% 98%;
    --border: 214.3 31.8% 91.4%;
    --input: 214.3 31.8% 91.4%;
    --ring: 199 89% 48%;
    --radius: 0.75rem;
  }

  .dark {
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;
    --card: 222.2 84% 4.9%;
    --card-foreground: 210 40% 98%;
    --popover: 222.2 84% 4.9%;
    --popover-foreground: 210 40% 98%;
    --primary: 199 89% 48%;
    --primary-foreground: 222.2 47.4% 11.2%;
    --secondary: 217.2 32.6% 17.5%;
    --secondary-foreground: 210 40% 98%;
    --muted: 217.2 32.6% 17.5%;
    --muted-foreground: 215 20.2% 65.1%;
    --accent: 217.2 32.6% 17.5%;
    --accent-foreground: 210 40% 98%;
    --destructive: 0 62.8% 30.6%;
    --destructive-foreground: 210 40% 98%;
    --border: 217.2 32.6% 17.5%;
    --input: 217.2 32.6% 17.5%;
    --ring: 199 89% 48%;
  }
}

@layer base {
  * {
    @apply border-border;
  }

  body {
    @apply bg-background text-foreground;
    font-feature-settings: "rlig" 1, "calt" 1;
  }
}

/* Custom scrollbar */
@layer utilities {
  .scrollbar-thin {
    scrollbar-width: thin;
    scrollbar-color: hsl(var(--muted)) transparent;
  }

  .scrollbar-thin::-webkit-scrollbar {
    width: 8px;
    height: 8px;
  }

  .scrollbar-thin::-webkit-scrollbar-track {
    background: transparent;
  }

  .scrollbar-thin::-webkit-scrollbar-thumb {
    background-color: hsl(var(--muted));
    border-radius: 4px;
  }

  .scrollbar-thin::-webkit-scrollbar-thumb:hover {
    background-color: hsl(var(--muted-foreground));
  }
}

/* Prose styles for markdown */
@layer components {
  .prose-chat {
    @apply prose prose-sm dark:prose-invert max-w-none;
    @apply prose-p:my-2 prose-headings:my-3;
    @apply prose-pre:bg-muted prose-pre:text-foreground;
    @apply prose-code:bg-muted prose-code:px-1 prose-code:py-0.5 prose-code:rounded;
  }
}
```

---

## 7. REAL-TIME COMMUNICATION

### 7.1 Socket.io Client Setup

```typescript
// src/services/socket/client.ts
import { io, Socket } from 'socket.io-client';
import { useAuthStore } from '@/stores/auth-store';

let socket: Socket | null = null;

export function getSocket(): Socket {
  if (!socket) {
    const token = useAuthStore.getState().token;

    socket = io(process.env.NEXT_PUBLIC_WS_URL!, {
      auth: { token },
      transports: ['websocket', 'polling'],
      reconnection: true,
      reconnectionAttempts: 5,
      reconnectionDelay: 1000,
      reconnectionDelayMax: 5000,
      timeout: 20000,
    });

    socket.on('connect', () => {
      console.log('Socket connected:', socket?.id);
    });

    socket.on('disconnect', (reason) => {
      console.log('Socket disconnected:', reason);
    });

    socket.on('connect_error', (error) => {
      console.error('Socket connection error:', error);
    });
  }

  return socket;
}

export function disconnectSocket(): void {
  if (socket) {
    socket.disconnect();
    socket = null;
  }
}
```

### 7.2 Socket Provider

```typescript
// src/providers/socket-provider.tsx
'use client';

import { createContext, useContext, useEffect, useState, ReactNode } from 'react';
import { Socket } from 'socket.io-client';
import { getSocket, disconnectSocket } from '@/services/socket/client';
import { useAuthStore } from '@/stores/auth-store';

interface SocketContextType {
  socket: Socket | null;
  isConnected: boolean;
}

const SocketContext = createContext<SocketContextType>({
  socket: null,
  isConnected: false,
});

export function SocketProvider({ children }: { children: ReactNode }) {
  const [socket, setSocket] = useState<Socket | null>(null);
  const [isConnected, setIsConnected] = useState(false);
  const { isAuthenticated, token } = useAuthStore();

  useEffect(() => {
    if (!isAuthenticated || !token) {
      disconnectSocket();
      setSocket(null);
      setIsConnected(false);
      return;
    }

    const socketInstance = getSocket();
    setSocket(socketInstance);

    socketInstance.on('connect', () => {
      setIsConnected(true);
    });

    socketInstance.on('disconnect', () => {
      setIsConnected(false);
    });

    return () => {
      disconnectSocket();
    };
  }, [isAuthenticated, token]);

  return (
    <SocketContext.Provider value={{ socket, isConnected }}>
      {children}
    </SocketContext.Provider>
  );
}

export function useSocket() {
  return useContext(SocketContext);
}
```

### 7.3 Socket Events

```typescript
// src/services/socket/events.ts

// Client to Server Events
export const CLIENT_EVENTS = {
  // Conversation events
  JOIN_CONVERSATION: 'join:conversation',
  LEAVE_CONVERSATION: 'leave:conversation',

  // Message events
  SEND_MESSAGE: 'message:send',
  EDIT_MESSAGE: 'message:edit',
  DELETE_MESSAGE: 'message:delete',

  // Typing events
  TYPING_START: 'typing:start',
  TYPING_STOP: 'typing:stop',

  // Group chat events
  JOIN_GROUP: 'group:join',
  LEAVE_GROUP: 'group:leave',
  INVITE_PARTICIPANT: 'group:invite',
  REMOVE_PARTICIPANT: 'group:remove',

  // Agent events
  ADD_AGENT: 'agent:add',
  REMOVE_AGENT: 'agent:remove',
  TRIGGER_SOLUTION: 'solution:trigger',
} as const;

// Server to Client Events
export const SERVER_EVENTS = {
  // Message events
  MESSAGE_NEW: 'message:new',
  MESSAGE_STREAM: 'message:stream',
  MESSAGE_STREAM_END: 'message:stream:end',
  MESSAGE_UPDATED: 'message:updated',
  MESSAGE_DELETED: 'message:deleted',

  // Typing events
  USER_TYPING: 'typing:user',
  AGENT_TYPING: 'typing:agent',
  TYPING_STOPPED: 'typing:stopped',

  // Participant events
  PARTICIPANT_JOINED: 'participant:joined',
  PARTICIPANT_LEFT: 'participant:left',
  PARTICIPANT_ONLINE: 'participant:online',
  PARTICIPANT_OFFLINE: 'participant:offline',

  // Solution events
  SOLUTION_STARTED: 'solution:started',
  SOLUTION_PROGRESS: 'solution:progress',
  SOLUTION_AGENT_UPDATE: 'solution:agent:update',
  SOLUTION_COMPLETED: 'solution:completed',
  SOLUTION_FAILED: 'solution:failed',

  // Error events
  ERROR: 'error',
} as const;
```

---

## 8. PERFORMANCE OPTIMIZATION

### 8.1 Next.js Configuration

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Enable React strict mode
  reactStrictMode: true,

  // Optimize images
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'multinotes.ai',
      },
      {
        protocol: 'https',
        hostname: '*.minio.multinotes.ai',
      },
    ],
    formats: ['image/avif', 'image/webp'],
    deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2048, 3840],
    imageSizes: [16, 32, 48, 64, 96, 128, 256, 384],
  },

  // Enable experimental features
  experimental: {
    // Optimize server components
    optimizePackageImports: ['lucide-react', '@radix-ui/react-icons'],
  },

  // Webpack configuration
  webpack: (config, { isServer }) => {
    // Optimize bundle size
    if (!isServer) {
      config.resolve.fallback = {
        ...config.resolve.fallback,
        fs: false,
        net: false,
        tls: false,
      };
    }
    return config;
  },

  // Headers for security and caching
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          {
            key: 'X-DNS-Prefetch-Control',
            value: 'on',
          },
          {
            key: 'X-Frame-Options',
            value: 'SAMEORIGIN',
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
        ],
      },
      {
        source: '/api/:path*',
        headers: [
          {
            key: 'Cache-Control',
            value: 'no-store, must-revalidate',
          },
        ],
      },
      {
        source: '/_next/static/:path*',
        headers: [
          {
            key: 'Cache-Control',
            value: 'public, max-age=31536000, immutable',
          },
        ],
      },
    ];
  },

  // Redirects
  async redirects() {
    return [
      {
        source: '/home',
        destination: '/chat',
        permanent: true,
      },
    ];
  },

  // Output configuration for Docker
  output: 'standalone',
};

module.exports = nextConfig;
```

### 8.2 Bundle Optimization

```typescript
// src/lib/dynamic-imports.ts
import dynamic from 'next/dynamic';

// Heavy components loaded dynamically
export const MarkdownRenderer = dynamic(
  () => import('@/components/shared/markdown-renderer'),
  { ssr: false }
);

export const CodeBlock = dynamic(
  () => import('@/components/shared/code-block'),
  { ssr: false }
);

export const PDFViewer = dynamic(
  () => import('@/components/solutions/pdf-viewer'),
  { ssr: false, loading: () => <div>Loading PDF viewer...</div> }
);

export const VideoPlayer = dynamic(
  () => import('@/components/shared/video-player'),
  { ssr: false }
);

export const RichTextEditor = dynamic(
  () => import('@/components/shared/rich-text-editor'),
  { ssr: false }
);
```

### 8.3 Performance Monitoring

```typescript
// src/lib/performance.ts
export function reportWebVitals(metric: any) {
  // Report to analytics
  console.log(metric);

  // Send to your analytics service
  if (process.env.NODE_ENV === 'production') {
    const body = JSON.stringify({
      name: metric.name,
      value: metric.value,
      id: metric.id,
      label: metric.label,
    });

    // Use sendBeacon for non-blocking
    if (navigator.sendBeacon) {
      navigator.sendBeacon('/api/analytics/vitals', body);
    } else {
      fetch('/api/analytics/vitals', {
        method: 'POST',
        body,
        keepalive: true,
      });
    }
  }
}

// Performance marks
export function measurePerformance(name: string, fn: () => void) {
  if (typeof performance === 'undefined') {
    fn();
    return;
  }

  performance.mark(`${name}-start`);
  fn();
  performance.mark(`${name}-end`);
  performance.measure(name, `${name}-start`, `${name}-end`);
}
```

---

## PART 2 COMPLETE

This completes Part 2 of the Technical Architecture document covering:

1. **Frontend Overview** - Technology stack and architecture diagram
2. **Project Structure** - Complete directory structure
3. **Component Architecture** - Component hierarchy and implementations
4. **State Management** - Zustand stores and TanStack Query
5. **Routing Architecture** - Route structure and middleware
6. **UI/UX Design System** - Design tokens and CSS variables
7. **Real-time Communication** - Socket.io setup
8. **Performance Optimization** - Next.js config and bundle optimization

**Next Part:** Backend Architecture & API Design (Part 3)
