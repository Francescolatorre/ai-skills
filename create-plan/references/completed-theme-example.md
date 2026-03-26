# Completed — Auth System

Archived milestones for the authentication system theme.

---

## [AU.1] — User Authentication Basics

**Completed:** 2026-02-15

**Ziel:** Users can register and log in with email/password.

### [AU.1.1] — Domain Types & Contracts

```
[AU.1.1.1]  Define User entity and AuthCredentials value object       ✅
            Datei: src/domain/models/user.ts
            ├── [x] User entity with id, email, passwordHash, createdAt
            ├── [x] AuthCredentials value object (email + password)
            └── [x] AuthResult union type (Success | InvalidCredentials | UserNotFound)

[AU.1.1.2]  Define AuthService port                                   ✅
            Datei: src/domain/ports/auth-service.ts
            ├── [x] register(credentials: AuthCredentials): Promise<AuthResult>
            └── [x] login(credentials: AuthCredentials): Promise<AuthResult>
```

### [AU.1.2] — Domain Logic & Tests

```
[AU.1.2.1]  Unit tests for AuthService                                ✅
            Datei: src/domain/__tests__/auth-service.test.ts
            ├── [x] Test successful registration
            ├── [x] Test duplicate email rejection
            ├── [x] Test successful login
            └── [x] Test invalid credentials

[AU.1.2.2]  Implement AuthService                                     ✅
            Datei: src/domain/services/auth-service.ts
            ├── [x] Registration with password hashing
            └── [x] Login with credential verification
```

### [AU.1.3] — API Layer

```
[AU.1.3.1]  Contract tests for /auth endpoints                        ✅
            Datei: src/api/__tests__/auth.contract.test.ts
            ├── [x] POST /auth/register contract
            └── [x] POST /auth/login contract

[AU.1.3.2]  Implement /auth endpoints                                 ✅
            Datei: src/api/routes/auth.ts
            ├── [x] POST /auth/register
            └── [x] POST /auth/login
```

**Gate:** `make check` green, contract tests green, manual login/register flow tested.

---

## [AU.3] — Password Reset Flow

**Completed:** 2026-03-10

**Ziel:** Users can reset their password via email link.

### [AU.3.1] — Domain Extension

```
[AU.3.1.1]  Add ResetToken value object and EmailService port         ✅
            Datei: src/domain/models/reset-token.ts, src/domain/ports/email-service.ts
            ├── [x] ResetToken with token, userId, expiresAt
            ├── [x] EmailService.sendResetLink(email, token)
            └── [x] AuthService.requestReset / confirmReset methods

[AU.3.1.2]  Unit tests for reset flow                                 ✅
            Datei: src/domain/__tests__/password-reset.test.ts
            ├── [x] Test token generation and expiry
            ├── [x] Test successful password reset
            └── [x] Test expired token rejection
```

### [AU.3.2] — API & UI

```
[AU.3.2.1]  POST /auth/reset-request and POST /auth/reset-confirm     ✅
            Datei: src/api/routes/auth.ts
            ├── [x] Endpoints with contract tests
            └── [x] Rate limiting on reset-request

[AU.3.2.2]  Reset password UI                                         ✅
            Datei: src/ui/pages/ResetPassword.tsx
            ├── [x] Request form (email input)
            ├── [x] Confirmation form (new password)
            └── [x] Success/error feedback
```

**Gate:** `make check` green, end-to-end reset flow manually tested.
