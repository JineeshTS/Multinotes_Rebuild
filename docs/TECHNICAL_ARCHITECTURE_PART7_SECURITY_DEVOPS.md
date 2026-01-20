# Multinotes AI - Technical Architecture Document
## Part 7: Security, Authentication & DevOps Architecture

**Version:** 1.0
**Last Updated:** January 2026
**Document Type:** Technical Specification

---

## Table of Contents
1. [Security Overview](#1-security-overview)
2. [Authentication System](#2-authentication-system)
3. [Authorization & RBAC](#3-authorization--rbac)
4. [Data Security & Encryption](#4-data-security--encryption)
5. [API Security](#5-api-security)
6. [Infrastructure Security](#6-infrastructure-security)
7. [CI/CD Pipeline](#7-cicd-pipeline)
8. [Monitoring & Observability](#8-monitoring--observability)
9. [Backup & Disaster Recovery](#9-backup--disaster-recovery)
10. [Deployment Procedures](#10-deployment-procedures)

---

## 1. Security Overview

### 1.1 Security Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                              SECURITY ARCHITECTURE                                       │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│  │                            PERIMETER SECURITY                                    │   │
│  │                                                                                   │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │   │
│  │  │  Cloudflare │  │    WAF      │  │   DDoS      │  │   SSL/TLS   │            │   │
│  │  │     CDN     │  │  Firewall   │  │  Protection │  │  Termination│            │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘            │   │
│  └─────────────────────────────────────────────────────────────────────────────────┘   │
│                                         │                                               │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│  │                           APPLICATION SECURITY                                   │   │
│  │                                                                                   │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │   │
│  │  │    JWT      │  │    RBAC     │  │   Input     │  │    Rate     │            │   │
│  │  │   Auth      │  │   Access    │  │  Validation │  │   Limiting  │            │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘            │   │
│  │                                                                                   │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │   │
│  │  │    CORS     │  │    CSRF     │  │    XSS      │  │    SQL      │            │   │
│  │  │   Policy    │  │  Protection │  │  Prevention │  │  Injection  │            │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘            │   │
│  └─────────────────────────────────────────────────────────────────────────────────┘   │
│                                         │                                               │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│  │                              DATA SECURITY                                       │   │
│  │                                                                                   │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │   │
│  │  │  Encryption │  │  Key        │  │   Data      │  │   Audit     │            │   │
│  │  │  at Rest    │  │  Management │  │  Masking    │  │   Logging   │            │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘            │   │
│  └─────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                          │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Security Principles

| Principle | Implementation |
|-----------|---------------|
| Defense in Depth | Multiple security layers at each level |
| Least Privilege | Minimal access rights for users and services |
| Zero Trust | Verify every request, trust nothing |
| Secure by Default | Security enabled in all default configurations |
| Fail Secure | System fails in a secure state |
| Audit Everything | Comprehensive logging of all security events |

### 1.3 Compliance Considerations

- **GDPR**: Data protection for EU users
- **CCPA**: California privacy compliance
- **SOC 2**: Security controls documentation
- **OWASP Top 10**: Protection against common vulnerabilities

---

## 2. Authentication System

### 2.1 JWT Configuration

```typescript
// src/config/auth.config.ts

export const authConfig = {
  jwt: {
    accessTokenSecret: process.env.JWT_ACCESS_SECRET!,
    refreshTokenSecret: process.env.JWT_REFRESH_SECRET!,
    accessTokenExpiry: '15m',
    refreshTokenExpiry: '7d',
    issuer: 'multinotes.com',
    audience: 'multinotes-api',
    algorithm: 'RS256' as const,
  },

  password: {
    saltRounds: 12,
    minLength: 8,
    maxLength: 128,
    requireUppercase: true,
    requireLowercase: true,
    requireNumbers: true,
    requireSpecialChars: true,
  },

  session: {
    maxDevices: 5,
    inactivityTimeout: 30 * 60 * 1000, // 30 minutes
    absoluteTimeout: 24 * 60 * 60 * 1000, // 24 hours
  },

  mfa: {
    issuer: 'Multinotes AI',
    window: 1, // Allow 1 time step variance
  },

  oauth: {
    google: {
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
      callbackUrl: '/api/auth/google/callback',
    },
    github: {
      clientId: process.env.GITHUB_CLIENT_ID!,
      clientSecret: process.env.GITHUB_CLIENT_SECRET!,
      callbackUrl: '/api/auth/github/callback',
    },
  },

  rateLimit: {
    login: {
      maxAttempts: 5,
      windowMs: 15 * 60 * 1000, // 15 minutes
      blockDurationMs: 60 * 60 * 1000, // 1 hour
    },
    register: {
      maxAttempts: 3,
      windowMs: 60 * 60 * 1000, // 1 hour
    },
    passwordReset: {
      maxAttempts: 3,
      windowMs: 60 * 60 * 1000, // 1 hour
    },
  },
};
```

### 2.2 Authentication Service

```typescript
// src/services/auth.service.ts

import bcrypt from 'bcryptjs';
import jwt from 'jsonwebtoken';
import { randomBytes } from 'crypto';
import { authenticator } from 'otplib';
import { PrismaClient, User, Session } from '@prisma/client';
import { authConfig } from '../config/auth.config';
import { redisService } from './redis.service';
import { EmailService } from './email.service';
import { AuditLogService } from './audit-log.service';

const prisma = new PrismaClient();

export interface TokenPayload {
  userId: string;
  email: string;
  role: string;
  sessionId: string;
  iat?: number;
  exp?: number;
}

export interface AuthTokens {
  accessToken: string;
  refreshToken: string;
  expiresIn: number;
}

export class AuthService {
  private emailService: EmailService;
  private auditLog: AuditLogService;

  constructor() {
    this.emailService = new EmailService();
    this.auditLog = new AuditLogService();
  }

  // ==================== Registration ====================

  async register(data: {
    email: string;
    password: string;
    firstName?: string;
    lastName?: string;
  }): Promise<{ user: User; tokens: AuthTokens }> {
    // Check if email exists
    const existing = await prisma.user.findUnique({
      where: { email: data.email.toLowerCase() },
    });

    if (existing) {
      throw new Error('Email already registered');
    }

    // Validate password strength
    this.validatePassword(data.password);

    // Hash password
    const passwordHash = await bcrypt.hash(data.password, authConfig.password.saltRounds);

    // Create user
    const user = await prisma.user.create({
      data: {
        email: data.email.toLowerCase(),
        passwordHash,
        firstName: data.firstName,
        lastName: data.lastName,
        emailVerified: false,
      },
    });

    // Create default wallet and subscription
    await Promise.all([
      prisma.wallet.create({ data: { userId: user.id } }),
      prisma.subscription.create({ data: { userId: user.id } }),
      prisma.userPreference.create({ data: { userId: user.id } }),
    ]);

    // Send verification email
    await this.sendVerificationEmail(user);

    // Create session and tokens
    const tokens = await this.createSession(user, {
      deviceType: 'web',
      userAgent: '',
      ipAddress: '',
    });

    // Audit log
    await this.auditLog.log({
      userId: user.id,
      action: 'user.registered',
      entityType: 'user',
      entityId: user.id,
    });

    return { user, tokens };
  }

  // ==================== Login ====================

  async login(data: {
    email: string;
    password: string;
    mfaCode?: string;
    deviceInfo?: {
      type: string;
      name: string;
      userAgent: string;
      ipAddress: string;
    };
  }): Promise<{ user: User; tokens: AuthTokens; requiresMfa?: boolean }> {
    const email = data.email.toLowerCase();

    // Check rate limiting
    const rateLimitKey = `login_attempts:${email}`;
    const attempts = await redisService.incr(rateLimitKey);

    if (attempts === 1) {
      await redisService.expire(rateLimitKey, authConfig.rateLimit.login.windowMs / 1000);
    }

    if (attempts > authConfig.rateLimit.login.maxAttempts) {
      await this.auditLog.log({
        action: 'auth.rate_limited',
        metadata: { email },
        ipAddress: data.deviceInfo?.ipAddress,
      });
      throw new Error('Too many login attempts. Please try again later.');
    }

    // Find user
    const user = await prisma.user.findUnique({
      where: { email },
    });

    if (!user || !user.passwordHash) {
      throw new Error('Invalid email or password');
    }

    // Check if account is locked
    if (user.lockedUntil && user.lockedUntil > new Date()) {
      throw new Error('Account is locked. Please try again later.');
    }

    // Verify password
    const validPassword = await bcrypt.compare(data.password, user.passwordHash);

    if (!validPassword) {
      // Increment failed attempts
      await prisma.user.update({
        where: { id: user.id },
        data: {
          failedLoginAttempts: { increment: 1 },
          ...(user.failedLoginAttempts >= 4 && {
            lockedUntil: new Date(Date.now() + authConfig.rateLimit.login.blockDurationMs),
          }),
        },
      });

      await this.auditLog.log({
        userId: user.id,
        action: 'auth.login_failed',
        metadata: { reason: 'invalid_password' },
        ipAddress: data.deviceInfo?.ipAddress,
      });

      throw new Error('Invalid email or password');
    }

    // Check MFA if enabled
    if (user.twoFactorEnabled) {
      if (!data.mfaCode) {
        return { user, tokens: null as any, requiresMfa: true };
      }

      const validMfa = this.verifyMfaCode(user.twoFactorSecret!, data.mfaCode);
      if (!validMfa) {
        throw new Error('Invalid MFA code');
      }
    }

    // Reset failed attempts
    await prisma.user.update({
      where: { id: user.id },
      data: {
        failedLoginAttempts: 0,
        lockedUntil: null,
        lastLoginAt: new Date(),
        lastLoginIp: data.deviceInfo?.ipAddress,
      },
    });

    // Clear rate limit
    await redisService.del(rateLimitKey);

    // Create session
    const tokens = await this.createSession(user, {
      deviceType: data.deviceInfo?.type || 'unknown',
      deviceName: data.deviceInfo?.name,
      userAgent: data.deviceInfo?.userAgent || '',
      ipAddress: data.deviceInfo?.ipAddress || '',
    });

    // Audit log
    await this.auditLog.log({
      userId: user.id,
      action: 'auth.login_success',
      ipAddress: data.deviceInfo?.ipAddress,
      userAgent: data.deviceInfo?.userAgent,
    });

    return { user, tokens };
  }

  // ==================== Session Management ====================

  async createSession(
    user: User,
    deviceInfo: {
      deviceType: string;
      deviceName?: string;
      userAgent: string;
      ipAddress: string;
    }
  ): Promise<AuthTokens> {
    // Check max devices
    const activeSessions = await prisma.session.count({
      where: { userId: user.id, isValid: true },
    });

    if (activeSessions >= authConfig.session.maxDevices) {
      // Remove oldest session
      const oldestSession = await prisma.session.findFirst({
        where: { userId: user.id, isValid: true },
        orderBy: { createdAt: 'asc' },
      });

      if (oldestSession) {
        await this.revokeSession(oldestSession.id);
      }
    }

    // Generate tokens
    const sessionId = randomBytes(32).toString('hex');

    const accessToken = this.generateAccessToken({
      userId: user.id,
      email: user.email,
      role: user.role,
      sessionId,
    });

    const refreshToken = this.generateRefreshToken({
      userId: user.id,
      email: user.email,
      role: user.role,
      sessionId,
    });

    // Create session in database
    const expiresAt = new Date(Date.now() + 7 * 24 * 60 * 60 * 1000); // 7 days

    await prisma.session.create({
      data: {
        id: sessionId,
        userId: user.id,
        token: this.hashToken(accessToken),
        refreshToken: this.hashToken(refreshToken),
        deviceType: deviceInfo.deviceType,
        deviceName: deviceInfo.deviceName,
        userAgent: deviceInfo.userAgent,
        ipAddress: deviceInfo.ipAddress,
        expiresAt,
      },
    });

    // Cache session in Redis
    await redisService.setSession(sessionId, {
      userId: user.id,
      role: user.role,
      createdAt: new Date().toISOString(),
    });

    return {
      accessToken,
      refreshToken,
      expiresIn: 15 * 60, // 15 minutes
    };
  }

  async refreshTokens(refreshToken: string): Promise<AuthTokens> {
    // Verify refresh token
    const payload = this.verifyRefreshToken(refreshToken);

    // Get session
    const session = await prisma.session.findUnique({
      where: { id: payload.sessionId },
      include: { user: true },
    });

    if (!session || !session.isValid) {
      throw new Error('Invalid session');
    }

    // Verify refresh token hash
    const tokenHash = this.hashToken(refreshToken);
    if (tokenHash !== session.refreshToken) {
      // Potential token reuse - revoke all sessions
      await this.revokeAllUserSessions(session.userId);
      throw new Error('Token reuse detected');
    }

    // Generate new tokens
    const newAccessToken = this.generateAccessToken({
      userId: session.user.id,
      email: session.user.email,
      role: session.user.role,
      sessionId: session.id,
    });

    const newRefreshToken = this.generateRefreshToken({
      userId: session.user.id,
      email: session.user.email,
      role: session.user.role,
      sessionId: session.id,
    });

    // Update session
    await prisma.session.update({
      where: { id: session.id },
      data: {
        token: this.hashToken(newAccessToken),
        refreshToken: this.hashToken(newRefreshToken),
        lastActivityAt: new Date(),
      },
    });

    return {
      accessToken: newAccessToken,
      refreshToken: newRefreshToken,
      expiresIn: 15 * 60,
    };
  }

  async revokeSession(sessionId: string): Promise<void> {
    await prisma.session.update({
      where: { id: sessionId },
      data: { isValid: false },
    });

    await redisService.del(`session:${sessionId}`);
  }

  async revokeAllUserSessions(userId: string): Promise<void> {
    const sessions = await prisma.session.findMany({
      where: { userId, isValid: true },
    });

    await prisma.session.updateMany({
      where: { userId },
      data: { isValid: false },
    });

    // Clear Redis
    for (const session of sessions) {
      await redisService.del(`session:${session.id}`);
    }

    await this.auditLog.log({
      userId,
      action: 'auth.all_sessions_revoked',
    });
  }

  // ==================== Token Generation ====================

  private generateAccessToken(payload: TokenPayload): string {
    return jwt.sign(payload, authConfig.jwt.accessTokenSecret, {
      expiresIn: authConfig.jwt.accessTokenExpiry,
      issuer: authConfig.jwt.issuer,
      audience: authConfig.jwt.audience,
    });
  }

  private generateRefreshToken(payload: TokenPayload): string {
    return jwt.sign(payload, authConfig.jwt.refreshTokenSecret, {
      expiresIn: authConfig.jwt.refreshTokenExpiry,
      issuer: authConfig.jwt.issuer,
      audience: authConfig.jwt.audience,
    });
  }

  verifyAccessToken(token: string): TokenPayload {
    return jwt.verify(token, authConfig.jwt.accessTokenSecret, {
      issuer: authConfig.jwt.issuer,
      audience: authConfig.jwt.audience,
    }) as TokenPayload;
  }

  private verifyRefreshToken(token: string): TokenPayload {
    return jwt.verify(token, authConfig.jwt.refreshTokenSecret, {
      issuer: authConfig.jwt.issuer,
      audience: authConfig.jwt.audience,
    }) as TokenPayload;
  }

  // ==================== MFA ====================

  async setupMfa(userId: string): Promise<{ secret: string; qrCode: string }> {
    const secret = authenticator.generateSecret();

    const user = await prisma.user.findUnique({ where: { id: userId } });
    if (!user) throw new Error('User not found');

    const otpAuthUrl = authenticator.keyuri(
      user.email,
      authConfig.mfa.issuer,
      secret
    );

    // Generate QR code
    const QRCode = await import('qrcode');
    const qrCode = await QRCode.toDataURL(otpAuthUrl);

    // Store secret temporarily until verified
    await redisService.set(`mfa_setup:${userId}`, secret, 600); // 10 minutes

    return { secret, qrCode };
  }

  async enableMfa(userId: string, code: string): Promise<void> {
    const secret = await redisService.get<string>(`mfa_setup:${userId}`);

    if (!secret) {
      throw new Error('MFA setup expired. Please start again.');
    }

    if (!this.verifyMfaCode(secret, code)) {
      throw new Error('Invalid MFA code');
    }

    await prisma.user.update({
      where: { id: userId },
      data: {
        twoFactorEnabled: true,
        twoFactorSecret: secret,
      },
    });

    await redisService.del(`mfa_setup:${userId}`);

    await this.auditLog.log({
      userId,
      action: 'security.mfa_enabled',
    });
  }

  async disableMfa(userId: string, code: string): Promise<void> {
    const user = await prisma.user.findUnique({ where: { id: userId } });

    if (!user || !user.twoFactorSecret) {
      throw new Error('MFA not enabled');
    }

    if (!this.verifyMfaCode(user.twoFactorSecret, code)) {
      throw new Error('Invalid MFA code');
    }

    await prisma.user.update({
      where: { id: userId },
      data: {
        twoFactorEnabled: false,
        twoFactorSecret: null,
      },
    });

    await this.auditLog.log({
      userId,
      action: 'security.mfa_disabled',
    });
  }

  private verifyMfaCode(secret: string, code: string): boolean {
    return authenticator.verify({
      token: code,
      secret,
    });
  }

  // ==================== Password Reset ====================

  async requestPasswordReset(email: string): Promise<void> {
    const user = await prisma.user.findUnique({
      where: { email: email.toLowerCase() },
    });

    // Always return success to prevent email enumeration
    if (!user) return;

    // Generate reset token
    const resetToken = randomBytes(32).toString('hex');
    const resetTokenHash = this.hashToken(resetToken);
    const expiresAt = new Date(Date.now() + 60 * 60 * 1000); // 1 hour

    // Store in Redis
    await redisService.set(
      `password_reset:${resetTokenHash}`,
      { userId: user.id, email: user.email },
      3600
    );

    // Send reset email
    await this.emailService.sendPasswordReset(user.email, resetToken);

    await this.auditLog.log({
      userId: user.id,
      action: 'auth.password_reset_requested',
    });
  }

  async resetPassword(token: string, newPassword: string): Promise<void> {
    const tokenHash = this.hashToken(token);
    const data = await redisService.get<{ userId: string; email: string }>(
      `password_reset:${tokenHash}`
    );

    if (!data) {
      throw new Error('Invalid or expired reset token');
    }

    // Validate new password
    this.validatePassword(newPassword);

    // Hash new password
    const passwordHash = await bcrypt.hash(newPassword, authConfig.password.saltRounds);

    // Update password
    await prisma.user.update({
      where: { id: data.userId },
      data: {
        passwordHash,
        failedLoginAttempts: 0,
        lockedUntil: null,
      },
    });

    // Revoke all sessions
    await this.revokeAllUserSessions(data.userId);

    // Delete reset token
    await redisService.del(`password_reset:${tokenHash}`);

    await this.auditLog.log({
      userId: data.userId,
      action: 'auth.password_reset_completed',
    });
  }

  // ==================== Utilities ====================

  private validatePassword(password: string): void {
    const { minLength, maxLength, requireUppercase, requireLowercase, requireNumbers, requireSpecialChars } =
      authConfig.password;

    if (password.length < minLength) {
      throw new Error(`Password must be at least ${minLength} characters`);
    }

    if (password.length > maxLength) {
      throw new Error(`Password must be at most ${maxLength} characters`);
    }

    if (requireUppercase && !/[A-Z]/.test(password)) {
      throw new Error('Password must contain at least one uppercase letter');
    }

    if (requireLowercase && !/[a-z]/.test(password)) {
      throw new Error('Password must contain at least one lowercase letter');
    }

    if (requireNumbers && !/[0-9]/.test(password)) {
      throw new Error('Password must contain at least one number');
    }

    if (requireSpecialChars && !/[!@#$%^&*(),.?":{}|<>]/.test(password)) {
      throw new Error('Password must contain at least one special character');
    }
  }

  private hashToken(token: string): string {
    const crypto = require('crypto');
    return crypto.createHash('sha256').update(token).digest('hex');
  }

  private async sendVerificationEmail(user: User): Promise<void> {
    const verificationToken = randomBytes(32).toString('hex');

    await redisService.set(
      `email_verify:${this.hashToken(verificationToken)}`,
      { userId: user.id },
      24 * 60 * 60 // 24 hours
    );

    await this.emailService.sendVerification(user.email, verificationToken);
  }
}
```

### 2.3 OAuth Service

```typescript
// src/services/oauth.service.ts

import { OAuth2Client } from 'google-auth-library';
import { Octokit } from '@octokit/rest';
import { PrismaClient } from '@prisma/client';
import { AuthService } from './auth.service';
import { authConfig } from '../config/auth.config';

const prisma = new PrismaClient();

export class OAuthService {
  private authService: AuthService;
  private googleClient: OAuth2Client;

  constructor() {
    this.authService = new AuthService();
    this.googleClient = new OAuth2Client(
      authConfig.oauth.google.clientId,
      authConfig.oauth.google.clientSecret,
      authConfig.oauth.google.callbackUrl
    );
  }

  // ==================== Google OAuth ====================

  getGoogleAuthUrl(): string {
    return this.googleClient.generateAuthUrl({
      access_type: 'offline',
      scope: [
        'https://www.googleapis.com/auth/userinfo.email',
        'https://www.googleapis.com/auth/userinfo.profile',
      ],
      prompt: 'consent',
    });
  }

  async handleGoogleCallback(code: string, deviceInfo: any) {
    // Exchange code for tokens
    const { tokens } = await this.googleClient.getToken(code);
    this.googleClient.setCredentials(tokens);

    // Get user info
    const oauth2 = await import('googleapis').then((g) =>
      g.google.oauth2({ version: 'v2', auth: this.googleClient })
    );
    const { data: googleUser } = await oauth2.userinfo.get();

    if (!googleUser.email) {
      throw new Error('Email not provided by Google');
    }

    // Find or create user
    let user = await prisma.user.findUnique({
      where: { email: googleUser.email },
    });

    if (user) {
      // Link OAuth account if not already linked
      await prisma.oAuthAccount.upsert({
        where: {
          provider_providerAccountId: {
            provider: 'google',
            providerAccountId: googleUser.id!,
          },
        },
        update: {
          accessToken: tokens.access_token,
          refreshToken: tokens.refresh_token,
          expiresAt: tokens.expiry_date ? new Date(tokens.expiry_date) : null,
        },
        create: {
          userId: user.id,
          provider: 'google',
          providerAccountId: googleUser.id!,
          accessToken: tokens.access_token,
          refreshToken: tokens.refresh_token,
          expiresAt: tokens.expiry_date ? new Date(tokens.expiry_date) : null,
        },
      });
    } else {
      // Create new user
      user = await prisma.user.create({
        data: {
          email: googleUser.email,
          emailVerified: true, // Google emails are verified
          firstName: googleUser.given_name,
          lastName: googleUser.family_name,
          avatarUrl: googleUser.picture,
          oauthAccounts: {
            create: {
              provider: 'google',
              providerAccountId: googleUser.id!,
              accessToken: tokens.access_token,
              refreshToken: tokens.refresh_token,
              expiresAt: tokens.expiry_date ? new Date(tokens.expiry_date) : null,
            },
          },
        },
      });

      // Create default resources
      await Promise.all([
        prisma.wallet.create({ data: { userId: user.id } }),
        prisma.subscription.create({ data: { userId: user.id } }),
        prisma.userPreference.create({ data: { userId: user.id } }),
      ]);
    }

    // Create session
    const authTokens = await this.authService.createSession(user, deviceInfo);

    return { user, tokens: authTokens };
  }

  // ==================== GitHub OAuth ====================

  getGitHubAuthUrl(): string {
    const params = new URLSearchParams({
      client_id: authConfig.oauth.github.clientId,
      redirect_uri: authConfig.oauth.github.callbackUrl,
      scope: 'user:email read:user',
    });

    return `https://github.com/login/oauth/authorize?${params}`;
  }

  async handleGitHubCallback(code: string, deviceInfo: any) {
    // Exchange code for access token
    const tokenResponse = await fetch(
      'https://github.com/login/oauth/access_token',
      {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          Accept: 'application/json',
        },
        body: JSON.stringify({
          client_id: authConfig.oauth.github.clientId,
          client_secret: authConfig.oauth.github.clientSecret,
          code,
        }),
      }
    );

    const { access_token } = await tokenResponse.json();

    // Get user info
    const octokit = new Octokit({ auth: access_token });
    const { data: githubUser } = await octokit.users.getAuthenticated();

    // Get primary email
    const { data: emails } = await octokit.users.listEmailsForAuthenticatedUser();
    const primaryEmail = emails.find((e) => e.primary)?.email;

    if (!primaryEmail) {
      throw new Error('Email not provided by GitHub');
    }

    // Find or create user
    let user = await prisma.user.findUnique({
      where: { email: primaryEmail },
    });

    if (user) {
      await prisma.oAuthAccount.upsert({
        where: {
          provider_providerAccountId: {
            provider: 'github',
            providerAccountId: String(githubUser.id),
          },
        },
        update: { accessToken: access_token },
        create: {
          userId: user.id,
          provider: 'github',
          providerAccountId: String(githubUser.id),
          accessToken: access_token,
        },
      });
    } else {
      user = await prisma.user.create({
        data: {
          email: primaryEmail,
          emailVerified: true,
          displayName: githubUser.name || githubUser.login,
          avatarUrl: githubUser.avatar_url,
          oauthAccounts: {
            create: {
              provider: 'github',
              providerAccountId: String(githubUser.id),
              accessToken: access_token,
            },
          },
        },
      });

      await Promise.all([
        prisma.wallet.create({ data: { userId: user.id } }),
        prisma.subscription.create({ data: { userId: user.id } }),
        prisma.userPreference.create({ data: { userId: user.id } }),
      ]);
    }

    const authTokens = await this.authService.createSession(user, deviceInfo);

    return { user, tokens: authTokens };
  }
}
```

---

## 3. Authorization & RBAC

### 3.1 Permission System

```typescript
// src/authorization/permissions.ts

export const PERMISSIONS = {
  // User Management
  'users:read': 'Read user profiles',
  'users:write': 'Update user profiles',
  'users:delete': 'Delete users',
  'users:admin': 'Full user administration',

  // Chat
  'chat:create': 'Create conversations',
  'chat:read': 'Read conversations',
  'chat:delete': 'Delete conversations',

  // Solutions
  'solutions:use': 'Use AI solutions',
  'solutions:advanced': 'Access advanced solutions',
  'solutions:unlimited': 'Unlimited solution usage',

  // Library
  'library:read': 'Read library items',
  'library:write': 'Create/edit library items',
  'library:delete': 'Delete library items',

  // Billing
  'billing:read': 'View billing information',
  'billing:write': 'Manage billing',

  // API
  'api:access': 'API access',
  'api:unlimited': 'Unlimited API access',

  // Teams
  'teams:create': 'Create teams',
  'teams:manage': 'Manage team settings',
  'teams:billing': 'Manage team billing',

  // Admin
  'admin:dashboard': 'Access admin dashboard',
  'admin:users': 'Manage all users',
  'admin:billing': 'Manage all billing',
  'admin:solutions': 'Manage solutions',
  'admin:system': 'System configuration',
} as const;

export type Permission = keyof typeof PERMISSIONS;

// Role definitions
export const ROLES = {
  USER: {
    name: 'User',
    permissions: [
      'chat:create',
      'chat:read',
      'solutions:use',
      'library:read',
      'library:write',
      'billing:read',
    ],
  },
  PREMIUM: {
    name: 'Premium User',
    permissions: [
      'chat:create',
      'chat:read',
      'chat:delete',
      'solutions:use',
      'solutions:advanced',
      'library:read',
      'library:write',
      'library:delete',
      'billing:read',
      'billing:write',
      'api:access',
    ],
  },
  ENTERPRISE: {
    name: 'Enterprise User',
    permissions: [
      'chat:create',
      'chat:read',
      'chat:delete',
      'solutions:use',
      'solutions:advanced',
      'solutions:unlimited',
      'library:read',
      'library:write',
      'library:delete',
      'billing:read',
      'billing:write',
      'api:access',
      'api:unlimited',
      'teams:create',
      'teams:manage',
    ],
  },
  ADMIN: {
    name: 'Administrator',
    permissions: Object.keys(PERMISSIONS) as Permission[],
  },
  SUPER_ADMIN: {
    name: 'Super Administrator',
    permissions: Object.keys(PERMISSIONS) as Permission[],
  },
} as const;

export type Role = keyof typeof ROLES;
```

### 3.2 Authorization Middleware

```typescript
// src/middleware/authorization.middleware.ts

import { Request, Response, NextFunction } from 'express';
import { PrismaClient } from '@prisma/client';
import { Permission, ROLES, Role } from '../authorization/permissions';

const prisma = new PrismaClient();

interface AuthRequest extends Request {
  user?: {
    id: string;
    email: string;
    role: string;
  };
}

export function authorize(...requiredPermissions: Permission[]) {
  return async (req: AuthRequest, res: Response, next: NextFunction) => {
    try {
      const user = req.user;

      if (!user) {
        return res.status(401).json({ error: 'Authentication required' });
      }

      // Get user role
      const role = user.role as Role;
      const roleConfig = ROLES[role];

      if (!roleConfig) {
        return res.status(403).json({ error: 'Invalid role' });
      }

      // Check permissions
      const hasAllPermissions = requiredPermissions.every((permission) =>
        roleConfig.permissions.includes(permission)
      );

      if (!hasAllPermissions) {
        return res.status(403).json({
          error: 'Insufficient permissions',
          required: requiredPermissions,
        });
      }

      next();
    } catch (error) {
      next(error);
    }
  };
}

export function authorizeResource(
  resourceType: 'conversation' | 'libraryItem' | 'solutionJob',
  paramName: string = 'id'
) {
  return async (req: AuthRequest, res: Response, next: NextFunction) => {
    try {
      const user = req.user;
      const resourceId = req.params[paramName];

      if (!user || !resourceId) {
        return res.status(401).json({ error: 'Authentication required' });
      }

      // Check resource ownership
      let hasAccess = false;

      switch (resourceType) {
        case 'conversation':
          const conversation = await prisma.conversation.findFirst({
            where: { id: resourceId, userId: user.id },
          });
          hasAccess = !!conversation;
          break;

        case 'libraryItem':
          const item = await prisma.libraryItem.findFirst({
            where: { id: resourceId, userId: user.id },
          });
          hasAccess = !!item;
          break;

        case 'solutionJob':
          const job = await prisma.solutionJob.findFirst({
            where: { id: resourceId, userId: user.id },
          });
          hasAccess = !!job;
          break;
      }

      // Admin override
      if (user.role === 'ADMIN' || user.role === 'SUPER_ADMIN') {
        hasAccess = true;
      }

      if (!hasAccess) {
        return res.status(403).json({ error: 'Access denied' });
      }

      next();
    } catch (error) {
      next(error);
    }
  };
}

export function authorizeSubscriptionTier(minTier: string) {
  const tierLevels = {
    FREE: 0,
    STARTER: 1,
    PROFESSIONAL: 2,
    BUSINESS: 3,
    ENTERPRISE: 4,
  };

  return async (req: AuthRequest, res: Response, next: NextFunction) => {
    try {
      const user = req.user;

      if (!user) {
        return res.status(401).json({ error: 'Authentication required' });
      }

      const subscription = await prisma.subscription.findUnique({
        where: { userId: user.id },
      });

      const userTierLevel = tierLevels[subscription?.tier || 'FREE'];
      const requiredTierLevel = tierLevels[minTier];

      if (userTierLevel < requiredTierLevel) {
        return res.status(403).json({
          error: 'Subscription upgrade required',
          currentTier: subscription?.tier || 'FREE',
          requiredTier: minTier,
        });
      }

      next();
    } catch (error) {
      next(error);
    }
  };
}
```

---

## 4. Data Security & Encryption

### 4.1 Encryption Service

```typescript
// src/services/encryption.service.ts

import crypto from 'crypto';

export class EncryptionService {
  private readonly algorithm = 'aes-256-gcm';
  private readonly keyLength = 32;
  private readonly ivLength = 16;
  private readonly tagLength = 16;
  private readonly masterKey: Buffer;

  constructor() {
    const masterKeyHex = process.env.ENCRYPTION_MASTER_KEY;
    if (!masterKeyHex || masterKeyHex.length !== 64) {
      throw new Error('Invalid ENCRYPTION_MASTER_KEY');
    }
    this.masterKey = Buffer.from(masterKeyHex, 'hex');
  }

  // Encrypt data
  encrypt(plaintext: string): string {
    const iv = crypto.randomBytes(this.ivLength);
    const cipher = crypto.createCipheriv(this.algorithm, this.masterKey, iv);

    let encrypted = cipher.update(plaintext, 'utf8', 'hex');
    encrypted += cipher.final('hex');

    const tag = cipher.getAuthTag();

    // Format: iv:tag:encrypted
    return `${iv.toString('hex')}:${tag.toString('hex')}:${encrypted}`;
  }

  // Decrypt data
  decrypt(ciphertext: string): string {
    const parts = ciphertext.split(':');
    if (parts.length !== 3) {
      throw new Error('Invalid ciphertext format');
    }

    const iv = Buffer.from(parts[0], 'hex');
    const tag = Buffer.from(parts[1], 'hex');
    const encrypted = parts[2];

    const decipher = crypto.createDecipheriv(this.algorithm, this.masterKey, iv);
    decipher.setAuthTag(tag);

    let decrypted = decipher.update(encrypted, 'hex', 'utf8');
    decrypted += decipher.final('utf8');

    return decrypted;
  }

  // Hash sensitive data (one-way)
  hash(data: string): string {
    return crypto.createHash('sha256').update(data).digest('hex');
  }

  // Generate secure random token
  generateToken(length: number = 32): string {
    return crypto.randomBytes(length).toString('hex');
  }

  // Encrypt API keys for storage
  encryptApiKey(apiKey: string): { encrypted: string; keyId: string } {
    const keyId = this.generateToken(8);
    const encrypted = this.encrypt(apiKey);

    return { encrypted, keyId };
  }

  // Decrypt API key
  decryptApiKey(encrypted: string): string {
    return this.decrypt(encrypted);
  }

  // Mask sensitive data for display
  maskApiKey(apiKey: string): string {
    if (apiKey.length <= 8) {
      return '****';
    }
    return `${apiKey.substring(0, 4)}...${apiKey.substring(apiKey.length - 4)}`;
  }

  // Secure comparison to prevent timing attacks
  secureCompare(a: string, b: string): boolean {
    if (a.length !== b.length) {
      return false;
    }
    return crypto.timingSafeEqual(Buffer.from(a), Buffer.from(b));
  }
}

export const encryptionService = new EncryptionService();
```

### 4.2 Data Masking

```typescript
// src/utils/data-masking.ts

export class DataMasker {
  // Mask email address
  static maskEmail(email: string): string {
    const [local, domain] = email.split('@');
    if (!domain) return '***@***';

    const maskedLocal =
      local.length > 2
        ? `${local[0]}${'*'.repeat(local.length - 2)}${local[local.length - 1]}`
        : '***';

    const domainParts = domain.split('.');
    const maskedDomain =
      domainParts.length > 1
        ? `${'*'.repeat(domainParts[0].length)}.${domainParts.slice(1).join('.')}`
        : '***';

    return `${maskedLocal}@${maskedDomain}`;
  }

  // Mask phone number
  static maskPhone(phone: string): string {
    const digits = phone.replace(/\D/g, '');
    if (digits.length < 4) return '****';

    return `${'*'.repeat(digits.length - 4)}${digits.slice(-4)}`;
  }

  // Mask credit card
  static maskCreditCard(cardNumber: string): string {
    const digits = cardNumber.replace(/\D/g, '');
    if (digits.length < 4) return '****';

    return `**** **** **** ${digits.slice(-4)}`;
  }

  // Mask IP address
  static maskIp(ip: string): string {
    if (ip.includes(':')) {
      // IPv6
      const parts = ip.split(':');
      return `${parts[0]}:${parts[1]}:****:****:****`;
    } else {
      // IPv4
      const parts = ip.split('.');
      return `${parts[0]}.${parts[1]}.***.***`;
    }
  }

  // Sanitize user object for logging
  static sanitizeUser(user: any): any {
    return {
      id: user.id,
      email: this.maskEmail(user.email),
      role: user.role,
      createdAt: user.createdAt,
    };
  }

  // Remove sensitive fields from object
  static removeSensitive<T extends object>(obj: T, fields: string[]): Partial<T> {
    const result = { ...obj };
    for (const field of fields) {
      delete result[field];
    }
    return result;
  }
}
```

---

## 5. API Security

### 5.1 Security Middleware

```typescript
// src/middleware/security.middleware.ts

import { Request, Response, NextFunction } from 'express';
import helmet from 'helmet';
import rateLimit from 'express-rate-limit';
import slowDown from 'express-slow-down';
import { redisService } from '../services/redis.service';
import { AuditLogService } from '../services/audit-log.service';

// Helmet security headers
export const securityHeaders = helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"],
      imgSrc: ["'self'", 'data:', 'https:'],
      connectSrc: ["'self'", 'wss:', 'https:'],
      fontSrc: ["'self'", 'https:', 'data:'],
      objectSrc: ["'none'"],
      frameAncestors: ["'none'"],
    },
  },
  crossOriginEmbedderPolicy: true,
  crossOriginOpenerPolicy: true,
  crossOriginResourcePolicy: { policy: 'same-site' },
  dnsPrefetchControl: true,
  frameguard: { action: 'deny' },
  hidePoweredBy: true,
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
    preload: true,
  },
  ieNoOpen: true,
  noSniff: true,
  originAgentCluster: true,
  permittedCrossDomainPolicies: { permittedPolicies: 'none' },
  referrerPolicy: { policy: 'strict-origin-when-cross-origin' },
  xssFilter: true,
});

// General rate limiter
export const generalRateLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // Limit each IP to 100 requests per window
  standardHeaders: true,
  legacyHeaders: false,
  message: {
    error: 'Too many requests, please try again later',
    retryAfter: 15 * 60,
  },
  skip: (req) => {
    // Skip rate limiting for certain paths
    return req.path === '/health';
  },
});

// Strict rate limiter for auth endpoints
export const authRateLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5,
  standardHeaders: true,
  legacyHeaders: false,
  message: {
    error: 'Too many authentication attempts',
    retryAfter: 15 * 60,
  },
});

// API rate limiter (based on API key)
export const apiRateLimiter = async (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  const apiKey = req.headers['x-api-key'] as string;

  if (!apiKey) {
    return res.status(401).json({ error: 'API key required' });
  }

  const rateLimitKey = `api_rate:${apiKey}`;
  const limit = 1000; // requests per hour
  const window = 60 * 60; // 1 hour

  try {
    const current = await redisService.incr(rateLimitKey);

    if (current === 1) {
      await redisService.expire(rateLimitKey, window);
    }

    const ttl = await redisService.ttl(rateLimitKey);

    res.setHeader('X-RateLimit-Limit', limit);
    res.setHeader('X-RateLimit-Remaining', Math.max(0, limit - current));
    res.setHeader('X-RateLimit-Reset', Date.now() + ttl * 1000);

    if (current > limit) {
      return res.status(429).json({
        error: 'API rate limit exceeded',
        retryAfter: ttl,
      });
    }

    next();
  } catch (error) {
    next(error);
  }
};

// Request validation middleware
export const validateRequest = (schema: any) => {
  return (req: Request, res: Response, next: NextFunction) => {
    const { error } = schema.validate(req.body, { abortEarly: false });

    if (error) {
      const errors = error.details.map((detail: any) => ({
        field: detail.path.join('.'),
        message: detail.message,
      }));

      return res.status(400).json({
        error: 'Validation failed',
        details: errors,
      });
    }

    next();
  };
};

// SQL injection prevention
export const sanitizeInput = (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  const dangerousPatterns = [
    /(\b(SELECT|INSERT|UPDATE|DELETE|DROP|UNION|ALTER|CREATE|TRUNCATE)\b)/gi,
    /(--|#|\/\*|\*\/)/g,
    /(\b(OR|AND)\b\s+\d+\s*=\s*\d+)/gi,
  ];

  const checkValue = (value: any): boolean => {
    if (typeof value === 'string') {
      return !dangerousPatterns.some((pattern) => pattern.test(value));
    }
    if (typeof value === 'object' && value !== null) {
      return Object.values(value).every(checkValue);
    }
    return true;
  };

  if (!checkValue(req.body) || !checkValue(req.query) || !checkValue(req.params)) {
    const auditLog = new AuditLogService();
    auditLog.log({
      action: 'security.sql_injection_attempt',
      ipAddress: req.ip,
      userAgent: req.get('user-agent'),
      metadata: { path: req.path },
    });

    return res.status(400).json({ error: 'Invalid input detected' });
  }

  next();
};

// XSS prevention
export const sanitizeOutput = (data: any): any => {
  if (typeof data === 'string') {
    return data
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;')
      .replace(/'/g, '&#039;');
  }

  if (Array.isArray(data)) {
    return data.map(sanitizeOutput);
  }

  if (typeof data === 'object' && data !== null) {
    const sanitized: any = {};
    for (const [key, value] of Object.entries(data)) {
      sanitized[key] = sanitizeOutput(value);
    }
    return sanitized;
  }

  return data;
};
```

### 5.2 Input Validation Schemas

```typescript
// src/validators/schemas.ts

import Joi from 'joi';

export const schemas = {
  // Auth schemas
  register: Joi.object({
    email: Joi.string().email().required(),
    password: Joi.string().min(8).max(128).required(),
    firstName: Joi.string().max(100).optional(),
    lastName: Joi.string().max(100).optional(),
  }),

  login: Joi.object({
    email: Joi.string().email().required(),
    password: Joi.string().required(),
    mfaCode: Joi.string().length(6).optional(),
  }),

  // Chat schemas
  createConversation: Joi.object({
    title: Joi.string().max(255).optional(),
    type: Joi.string().valid('SOLO', 'MULTI_LLM', 'GROUP').default('SOLO'),
    systemPrompt: Joi.string().max(10000).optional(),
    llmConfigs: Joi.array()
      .items(
        Joi.object({
          provider: Joi.string().valid('OPENAI', 'ANTHROPIC', 'GOOGLE').required(),
          model: Joi.string().required(),
          temperature: Joi.number().min(0).max(2).optional(),
        })
      )
      .optional(),
  }),

  sendMessage: Joi.object({
    content: Joi.string().max(100000).required(),
    parentMessageId: Joi.string().uuid().optional(),
    attachments: Joi.array()
      .items(
        Joi.object({
          fileId: Joi.string().uuid().required(),
          fileName: Joi.string().max(255).required(),
          fileType: Joi.string().required(),
          fileSize: Joi.number().max(50 * 1024 * 1024).required(), // 50MB max
        })
      )
      .max(10)
      .optional(),
  }),

  // Solution schemas
  runSolution: Joi.object({
    solutionId: Joi.string().uuid().required(),
    input: Joi.object().required(),
    config: Joi.object().optional(),
  }),

  // Library schemas
  createLibraryItem: Joi.object({
    title: Joi.string().max(255).required(),
    content: Joi.string().max(500000).required(),
    folderId: Joi.string().uuid().optional(),
    tags: Joi.array().items(Joi.string().max(50)).max(20).optional(),
  }),

  // Billing schemas
  addFunds: Joi.object({
    amount: Joi.number().min(5).max(10000).required(),
    paymentMethodId: Joi.string().required(),
  }),
};
```

---

## 6. Infrastructure Security

### 6.1 UFW Firewall Configuration

```bash
#!/bin/bash
# /scripts/setup-firewall.sh

# Reset UFW to defaults
sudo ufw --force reset

# Default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# SSH (rate limited)
sudo ufw limit ssh

# HTTP/HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# WebSocket (if separate port)
# sudo ufw allow 3001/tcp

# Allow localhost for internal services
sudo ufw allow from 127.0.0.1

# Docker network (internal)
sudo ufw allow from 172.16.0.0/12

# Block common attack ports
sudo ufw deny 23/tcp   # Telnet
sudo ufw deny 135/tcp  # MS RPC
sudo ufw deny 137/udp  # NetBIOS
sudo ufw deny 138/udp  # NetBIOS
sudo ufw deny 139/tcp  # NetBIOS
sudo ufw deny 445/tcp  # SMB

# Enable UFW
sudo ufw --force enable

# Show status
sudo ufw status verbose
```

### 6.2 Fail2Ban Configuration

```ini
# /etc/fail2ban/jail.local

[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 5
banaction = ufw
ignoreip = 127.0.0.1/8

[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 86400

[nginx-http-auth]
enabled = true
port = http,https
filter = nginx-http-auth
logpath = /var/log/nginx/error.log
maxretry = 5

[nginx-limit-req]
enabled = true
port = http,https
filter = nginx-limit-req
logpath = /var/log/nginx/error.log
maxretry = 10

[multinotes-auth]
enabled = true
port = http,https
filter = multinotes-auth
logpath = /var/log/multinotes/auth.log
maxretry = 5
bantime = 3600
```

```ini
# /etc/fail2ban/filter.d/multinotes-auth.conf

[Definition]
failregex = ^.*"action":"auth\.login_failed".*"ipAddress":"<HOST>".*$
            ^.*"action":"auth\.rate_limited".*"ip":"<HOST>".*$
ignoreregex =
```

### 6.3 SSL/TLS Configuration

```nginx
# /etc/nginx/conf.d/ssl.conf

# SSL protocols and ciphers
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers on;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;

# OCSP Stapling
ssl_stapling on;
ssl_stapling_verify on;
resolver 1.1.1.1 8.8.8.8 valid=300s;
resolver_timeout 5s;

# SSL session settings
ssl_session_timeout 1d;
ssl_session_cache shared:SSL:50m;
ssl_session_tickets off;

# DH parameters
ssl_dhparam /etc/nginx/ssl/dhparam.pem;

# HSTS
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
```

---

## 7. CI/CD Pipeline

### 7.1 GitHub Actions Workflow

```yaml
# .github/workflows/deploy.yml

name: Deploy to Production

on:
  push:
    branches: [main]
  workflow_dispatch:

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run linting
        run: npm run lint

      - name: Run type checking
        run: npm run type-check

      - name: Run tests
        run: npm run test:ci
        env:
          DATABASE_URL: ${{ secrets.TEST_DATABASE_URL }}

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          token: ${{ secrets.CODECOV_TOKEN }}

  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Snyk security scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}

      - name: Run OWASP dependency check
        uses: dependency-check/Dependency-Check_Action@main
        with:
          path: '.'
          format: 'HTML'

  build:
    needs: [test, security-scan]
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v4

      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha
            type=raw,value=latest

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment: production

    steps:
      - uses: actions/checkout@v4

      - name: Deploy to VPS
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USERNAME }}
          key: ${{ secrets.VPS_SSH_KEY }}
          script: |
            cd /opt/multinotes

            # Pull latest images
            docker compose pull

            # Run database migrations
            docker compose exec -T api npx prisma migrate deploy

            # Deploy with zero downtime
            docker compose up -d --no-deps --scale api=2 api
            sleep 30
            docker compose up -d --no-deps --scale api=1 api

            # Clean up old images
            docker image prune -f

      - name: Health check
        run: |
          for i in {1..10}; do
            status=$(curl -s -o /dev/null -w "%{http_code}" https://api.multinotes.com/health)
            if [ "$status" = "200" ]; then
              echo "Health check passed"
              exit 0
            fi
            echo "Health check attempt $i failed, retrying..."
            sleep 10
          done
          echo "Health check failed after 10 attempts"
          exit 1

      - name: Notify on failure
        if: failure()
        uses: 8398a7/action-slack@v3
        with:
          status: failure
          fields: repo,message,commit,author
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

### 7.2 Deployment Script

```bash
#!/bin/bash
# /scripts/deploy.sh

set -e

# Configuration
DEPLOY_DIR="/opt/multinotes"
BACKUP_DIR="/var/backups/multinotes/deployments"
LOG_FILE="/var/log/multinotes/deploy.log"

# Colors
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

log() {
    echo -e "${GREEN}[$(date '+%Y-%m-%d %H:%M:%S')]${NC} $1" | tee -a $LOG_FILE
}

error() {
    echo -e "${RED}[$(date '+%Y-%m-%d %H:%M:%S')] ERROR:${NC} $1" | tee -a $LOG_FILE
    exit 1
}

warn() {
    echo -e "${YELLOW}[$(date '+%Y-%m-%d %H:%M:%S')] WARNING:${NC} $1" | tee -a $LOG_FILE
}

# Pre-deployment checks
pre_deploy() {
    log "Running pre-deployment checks..."

    # Check disk space
    DISK_USAGE=$(df / | tail -1 | awk '{print $5}' | sed 's/%//')
    if [ "$DISK_USAGE" -gt 90 ]; then
        error "Disk usage is above 90%. Aborting deployment."
    fi

    # Check if services are running
    if ! docker compose ps | grep -q "Up"; then
        warn "Some services are not running"
    fi

    log "Pre-deployment checks passed"
}

# Create backup before deployment
backup() {
    log "Creating backup..."

    TIMESTAMP=$(date +%Y%m%d_%H%M%S)
    BACKUP_PATH="$BACKUP_DIR/backup_$TIMESTAMP"

    mkdir -p $BACKUP_PATH

    # Backup database
    docker compose exec -T postgres pg_dump -U multinotes multinotes_ai > "$BACKUP_PATH/database.sql"

    # Backup environment files
    cp $DEPLOY_DIR/.env "$BACKUP_PATH/.env"

    # Backup docker compose file
    cp $DEPLOY_DIR/docker-compose.yml "$BACKUP_PATH/docker-compose.yml"

    log "Backup created at $BACKUP_PATH"
}

# Pull latest images
pull_images() {
    log "Pulling latest Docker images..."

    cd $DEPLOY_DIR
    docker compose pull

    log "Images pulled successfully"
}

# Run database migrations
migrate() {
    log "Running database migrations..."

    docker compose exec -T api npx prisma migrate deploy

    log "Migrations completed"
}

# Deploy services
deploy() {
    log "Deploying services..."

    cd $DEPLOY_DIR

    # Rolling update for API services
    docker compose up -d --no-deps api

    # Wait for health check
    sleep 10

    # Update other services
    docker compose up -d

    log "Services deployed"
}

# Health check
health_check() {
    log "Running health checks..."

    MAX_ATTEMPTS=10
    ATTEMPT=0

    while [ $ATTEMPT -lt $MAX_ATTEMPTS ]; do
        STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/health)

        if [ "$STATUS" = "200" ]; then
            log "Health check passed"
            return 0
        fi

        ATTEMPT=$((ATTEMPT + 1))
        log "Health check attempt $ATTEMPT/$MAX_ATTEMPTS failed, retrying..."
        sleep 5
    done

    error "Health check failed after $MAX_ATTEMPTS attempts"
}

# Cleanup
cleanup() {
    log "Cleaning up..."

    # Remove old images
    docker image prune -f

    # Remove old backups (keep last 5)
    cd $BACKUP_DIR
    ls -t | tail -n +6 | xargs -r rm -rf

    log "Cleanup completed"
}

# Rollback
rollback() {
    log "Rolling back to previous version..."

    LATEST_BACKUP=$(ls -t $BACKUP_DIR | head -1)

    if [ -z "$LATEST_BACKUP" ]; then
        error "No backup found for rollback"
    fi

    # Restore database
    docker compose exec -T postgres psql -U multinotes -d multinotes_ai < "$BACKUP_DIR/$LATEST_BACKUP/database.sql"

    # Restore compose file
    cp "$BACKUP_DIR/$LATEST_BACKUP/docker-compose.yml" $DEPLOY_DIR/docker-compose.yml

    # Restart services
    docker compose up -d

    log "Rollback completed"
}

# Main deployment flow
main() {
    log "Starting deployment..."

    pre_deploy
    backup
    pull_images
    migrate
    deploy
    health_check
    cleanup

    log "Deployment completed successfully!"
}

# Handle arguments
case "${1:-deploy}" in
    deploy)
        main
        ;;
    rollback)
        rollback
        ;;
    backup)
        backup
        ;;
    health)
        health_check
        ;;
    *)
        echo "Usage: $0 {deploy|rollback|backup|health}"
        exit 1
        ;;
esac
```

---

## 8. Monitoring & Observability

### 8.1 Prometheus Configuration

```yaml
# prometheus/prometheus.yml

global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093

rule_files:
  - /etc/prometheus/rules/*.yml

scrape_configs:
  # Prometheus self-monitoring
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Node exporter
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']

  # API server metrics
  - job_name: 'api'
    static_configs:
      - targets: ['api:3000']
    metrics_path: /metrics

  # AI service metrics
  - job_name: 'ai-service'
    static_configs:
      - targets: ['ai-service:8000']
    metrics_path: /metrics

  # PostgreSQL metrics
  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']

  # Redis metrics
  - job_name: 'redis'
    static_configs:
      - targets: ['redis-exporter:9121']

  # Nginx metrics
  - job_name: 'nginx'
    static_configs:
      - targets: ['nginx-exporter:9113']
```

### 8.2 Alert Rules

```yaml
# prometheus/rules/alerts.yml

groups:
  - name: system
    rules:
      - alert: HighCPUUsage
        expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: High CPU usage detected
          description: CPU usage is above 80% for more than 5 minutes

      - alert: HighMemoryUsage
        expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: High memory usage detected
          description: Memory usage is above 85%

      - alert: DiskSpaceLow
        expr: (node_filesystem_avail_bytes{fstype!="tmpfs"} / node_filesystem_size_bytes{fstype!="tmpfs"}) * 100 < 15
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: Low disk space
          description: Disk space is below 15%

  - name: application
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: High error rate detected
          description: Error rate is above 5%

      - alert: HighLatency
        expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 2
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: High latency detected
          description: 95th percentile latency is above 2 seconds

      - alert: ServiceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: Service is down
          description: "{{ $labels.job }} is not responding"

  - name: database
    rules:
      - alert: PostgreSQLDown
        expr: pg_up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: PostgreSQL is down

      - alert: PostgreSQLHighConnections
        expr: pg_stat_activity_count > 150
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: High number of PostgreSQL connections

      - alert: RedisDown
        expr: redis_up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: Redis is down

      - alert: RedisHighMemory
        expr: redis_memory_used_bytes / redis_memory_max_bytes > 0.85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: Redis memory usage is high
```

### 8.3 Grafana Dashboard

```json
{
  "dashboard": {
    "title": "Multinotes AI Overview",
    "panels": [
      {
        "title": "Request Rate",
        "type": "graph",
        "gridPos": { "h": 8, "w": 12, "x": 0, "y": 0 },
        "targets": [
          {
            "expr": "rate(http_requests_total[5m])",
            "legendFormat": "{{method}} {{path}}"
          }
        ]
      },
      {
        "title": "Error Rate",
        "type": "graph",
        "gridPos": { "h": 8, "w": 12, "x": 12, "y": 0 },
        "targets": [
          {
            "expr": "rate(http_requests_total{status=~\"5..\"}[5m])",
            "legendFormat": "5xx errors"
          }
        ]
      },
      {
        "title": "Response Time (p95)",
        "type": "graph",
        "gridPos": { "h": 8, "w": 12, "x": 0, "y": 8 },
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))",
            "legendFormat": "p95"
          }
        ]
      },
      {
        "title": "Active Users",
        "type": "stat",
        "gridPos": { "h": 4, "w": 6, "x": 12, "y": 8 },
        "targets": [
          {
            "expr": "active_users_total"
          }
        ]
      },
      {
        "title": "Active Jobs",
        "type": "stat",
        "gridPos": { "h": 4, "w": 6, "x": 18, "y": 8 },
        "targets": [
          {
            "expr": "active_workflows"
          }
        ]
      }
    ]
  }
}
```

---

## 9. Backup & Disaster Recovery

### 9.1 Automated Backup Script

```bash
#!/bin/bash
# /scripts/backup-full.sh

set -e

# Configuration
BACKUP_DIR="/var/backups/multinotes"
S3_BUCKET="s3://multinotes-backups"  # Optional: for offsite backup
RETENTION_DAYS=30
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

# Create backup directories
mkdir -p "$BACKUP_DIR/daily"
mkdir -p "$BACKUP_DIR/weekly"
mkdir -p "$BACKUP_DIR/monthly"

# Determine backup type
DAY_OF_WEEK=$(date +%u)
DAY_OF_MONTH=$(date +%d)

if [ "$DAY_OF_MONTH" = "01" ]; then
    BACKUP_TYPE="monthly"
elif [ "$DAY_OF_WEEK" = "7" ]; then
    BACKUP_TYPE="weekly"
else
    BACKUP_TYPE="daily"
fi

BACKUP_PATH="$BACKUP_DIR/$BACKUP_TYPE/backup_$TIMESTAMP"
mkdir -p "$BACKUP_PATH"

echo "Starting $BACKUP_TYPE backup at $(date)"

# 1. PostgreSQL backup
echo "Backing up PostgreSQL..."
PGPASSWORD=$POSTGRES_PASSWORD pg_dump \
    -h localhost \
    -U multinotes_user \
    -d multinotes_ai \
    -F c \
    -f "$BACKUP_PATH/postgres.dump"

# 2. Redis backup
echo "Backing up Redis..."
redis-cli -a $REDIS_PASSWORD BGSAVE
sleep 5
cp /var/lib/redis/dump.rdb "$BACKUP_PATH/redis.rdb"

# 3. MinIO/Files backup
echo "Backing up files..."
mc mirror minio/multinotes-files "$BACKUP_PATH/files/" --overwrite

# 4. Configuration backup
echo "Backing up configurations..."
cp /opt/multinotes/.env "$BACKUP_PATH/env.encrypted"
cp /opt/multinotes/docker-compose.yml "$BACKUP_PATH/docker-compose.yml"

# 5. Compress backup
echo "Compressing backup..."
tar -czf "$BACKUP_PATH.tar.gz" -C "$(dirname $BACKUP_PATH)" "$(basename $BACKUP_PATH)"
rm -rf "$BACKUP_PATH"

# 6. Calculate checksum
sha256sum "$BACKUP_PATH.tar.gz" > "$BACKUP_PATH.tar.gz.sha256"

# 7. Upload to offsite storage (optional)
if command -v aws &> /dev/null; then
    echo "Uploading to S3..."
    aws s3 cp "$BACKUP_PATH.tar.gz" "$S3_BUCKET/$BACKUP_TYPE/"
    aws s3 cp "$BACKUP_PATH.tar.gz.sha256" "$S3_BUCKET/$BACKUP_TYPE/"
fi

# 8. Cleanup old backups
echo "Cleaning up old backups..."
find "$BACKUP_DIR/daily" -name "*.tar.gz" -mtime +7 -delete
find "$BACKUP_DIR/weekly" -name "*.tar.gz" -mtime +30 -delete
find "$BACKUP_DIR/monthly" -name "*.tar.gz" -mtime +365 -delete

# 9. Log backup completion
BACKUP_SIZE=$(du -h "$BACKUP_PATH.tar.gz" | cut -f1)
echo "Backup completed at $(date). Size: $BACKUP_SIZE"

# Send notification
curl -X POST "$SLACK_WEBHOOK" \
    -H 'Content-Type: application/json' \
    -d "{\"text\": \"Backup completed: $BACKUP_TYPE - $BACKUP_SIZE\"}"
```

### 9.2 Disaster Recovery Plan

```markdown
# Disaster Recovery Plan

## Recovery Time Objectives (RTO)
- Critical services: 1 hour
- Full system: 4 hours

## Recovery Point Objectives (RPO)
- Database: 1 hour (point-in-time recovery)
- Files: 24 hours

## Recovery Procedures

### 1. Complete System Failure

1. Provision new VPS with same specifications
2. Install Docker and dependencies
3. Restore from latest backup:
   ```bash
   ./scripts/restore-full.sh /path/to/backup.tar.gz
   ```
4. Update DNS records if IP changed
5. Verify all services are running
6. Run health checks

### 2. Database Corruption

1. Stop API services
2. Restore PostgreSQL from backup:
   ```bash
   pg_restore -d multinotes_ai /path/to/postgres.dump
   ```
3. Verify data integrity
4. Restart services

### 3. Redis Failure

1. Stop services using Redis
2. Restore from RDB:
   ```bash
   cp /path/to/redis.rdb /var/lib/redis/dump.rdb
   systemctl restart redis
   ```
3. Rebuild cache if needed

### 4. File Storage Loss

1. Restore from MinIO backup
2. Verify file integrity
3. Update any stale URLs

## Communication Plan

1. Internal notification within 15 minutes
2. User notification within 30 minutes
3. Status page updates every 30 minutes
4. Post-incident report within 24 hours
```

---

## 10. Deployment Procedures

### 10.1 Environment Setup

```bash
#!/bin/bash
# /scripts/setup-environment.sh

set -e

echo "Setting up Multinotes production environment..."

# 1. Update system
sudo apt update && sudo apt upgrade -y

# 2. Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

# 3. Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# 4. Install additional tools
sudo apt install -y \
    nginx \
    certbot \
    python3-certbot-nginx \
    fail2ban \
    ufw \
    htop \
    iotop \
    nethogs

# 5. Create application directory
sudo mkdir -p /opt/multinotes
sudo chown $USER:$USER /opt/multinotes

# 6. Create log directories
sudo mkdir -p /var/log/multinotes
sudo chown $USER:$USER /var/log/multinotes

# 7. Create backup directories
sudo mkdir -p /var/backups/multinotes
sudo chown $USER:$USER /var/backups/multinotes

# 8. Setup firewall
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw --force enable

# 9. Setup fail2ban
sudo systemctl enable fail2ban
sudo systemctl start fail2ban

# 10. Setup SSL certificate
sudo certbot --nginx -d multinotes.com -d api.multinotes.com

# 11. Setup cron jobs
(crontab -l 2>/dev/null; echo "0 2 * * * /opt/multinotes/scripts/backup-full.sh") | crontab -
(crontab -l 2>/dev/null; echo "0 3 * * * certbot renew --quiet") | crontab -

echo "Environment setup complete!"
```

### 10.2 Production Checklist

```markdown
# Production Deployment Checklist

## Pre-Deployment
- [ ] All tests passing
- [ ] Security scan completed
- [ ] Database migrations tested
- [ ] Environment variables configured
- [ ] SSL certificates valid
- [ ] Backup verified

## Deployment
- [ ] Create backup before deployment
- [ ] Pull latest Docker images
- [ ] Run database migrations
- [ ] Deploy services
- [ ] Verify health checks
- [ ] Check error logs

## Post-Deployment
- [ ] Verify all endpoints responding
- [ ] Check WebSocket connections
- [ ] Verify email sending
- [ ] Test payment processing
- [ ] Monitor error rates
- [ ] Update status page

## Rollback Triggers
- Error rate > 5%
- Response time > 5s
- Health check failures
- Critical security vulnerability
```

---

## Summary

This Security, Authentication & DevOps Architecture document covers:

1. **Authentication System**: JWT-based auth with MFA, OAuth, session management
2. **Authorization**: RBAC with fine-grained permissions
3. **Data Security**: Encryption, key management, data masking
4. **API Security**: Rate limiting, input validation, security headers
5. **Infrastructure Security**: Firewall, Fail2ban, SSL/TLS
6. **CI/CD Pipeline**: Automated testing, security scanning, deployment
7. **Monitoring**: Prometheus, Grafana, alerting
8. **Backup & DR**: Automated backups, disaster recovery procedures
9. **Deployment**: Production setup and procedures

---

## Complete Architecture Document Index

| Part | Title | Description |
|------|-------|-------------|
| 1 | Infrastructure Architecture | VPS setup, Docker, Nginx, system tuning |
| 2 | Frontend Architecture | Next.js, React, state management, components |
| 3 | Backend Architecture | Node.js API, services, workers |
| 4 | Database Architecture | PostgreSQL, Redis, Elasticsearch, Prisma |
| 5 | Multi-Agent System | AI orchestration, LLM integration, agents |
| 6 | Real-time Architecture | WebSockets, Socket.io, streaming |
| 7 | Security & DevOps | Auth, encryption, CI/CD, monitoring |

---

*Document Version: 1.0 | Last Updated: January 2026*
*Total Technical Architecture: 7 Parts Complete*
